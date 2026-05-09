# MySQL 核心问题深度解析

---

## 目录
1. [SQL 优化：从哪些方面入手](#1-sql-优化从哪些方面入手)
2. [MySQL 如何实现 MVCC](#2-mysql-如何实现-mvcc)
3. [MySQL 为什么单表数据过千万就会慢](#3-mysql-为什么单表数据过千万就会慢)

---

## 1. SQL 优化：从哪些方面入手

### 1.1 优化总览

```
SQL 优化
├── 📊 执行计划分析 (EXPLAIN)
├── 🔍 索引优化
├── ✍️ SQL 写法优化
├── 🗂️ 表结构优化
├── ⚙️ MySQL 配置优化
└── 🏗️ 架构层面优化
```

### 1.2 执行计划分析 — 一切优化的起点

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 100 AND status = 'paid';
```

**关键字段解读：**

| 字段 | 含义 | 理想值 |
|------|------|--------|
| `type` | 访问类型 | `const` > `eq_ref` > `ref` > `range` > `index` > `ALL` |
| `key` | 实际使用的索引 | 非 NULL |
| `rows` | 预估扫描行数 | 越小越好 |
| `Extra` | 额外信息 | 避免 `Using filesort`、`Using temporary` |
| `key_len` | 索引使用长度 | 越大说明复合索引利用率越高 |

### 1.3 索引优化

#### 场景一：最左前缀原则

```sql
-- 复合索引: (a, b, c)
CREATE INDEX idx_abc ON t(a, b, c);

-- ✅ 走索引
SELECT * FROM t WHERE a = 1;
SELECT * FROM t WHERE a = 1 AND b = 2;
SELECT * FROM t WHERE a = 1 AND b = 2 AND c = 3;
SELECT * FROM t WHERE a = 1 AND b > 2 AND c = 3;  -- c 不走，b 走 range

-- ❌ 不走索引
SELECT * FROM t WHERE b = 2;           -- 跳过了 a
SELECT * FROM t WHERE b = 2 AND c = 3; -- 跳过了 a
SELECT * FROM t WHERE a = 1 AND c = 3; -- 跳过了 b（c 不走）
```

#### 场景二：索引失效的常见陷阱

```sql
-- 1. 函数/计算破坏索引
-- ❌ WHERE YEAR(create_time) = 2024
-- ✅ WHERE create_time >= '2024-01-01' AND create_time < '2025-01-01'

-- 2. 隐式类型转换
-- ❌ WHERE phone = 13800138000    -- phone 是 VARCHAR
-- ✅ WHERE phone = '13800138000'

-- 3. LIKE 前置通配符
-- ❌ WHERE name LIKE '%张三'
-- ✅ WHERE name LIKE '张三%'

-- 4. OR 条件两边不都有索引
-- ❌ WHERE a = 1 OR b = 2    -- b 没有索引
-- ✅ SELECT * FROM t WHERE a = 1 UNION ALL SELECT * FROM t WHERE b = 2

-- 5. != / <> / NOT IN 通常不走索引
-- ❌ WHERE status != 'deleted'
-- ✅ 改业务逻辑，或用覆盖索引兜底
```

#### 场景三：覆盖索引 vs 回表

```sql
-- 普通索引 (user_id) → 查到主键 → 回表查完整行（2次 IO）
SELECT * FROM orders WHERE user_id = 100;

-- 覆盖索引 (user_id, amount, status) → 索引包含全部所需字段 → 不回表（1次 IO）
SELECT user_id, amount, status FROM orders WHERE user_id = 100;
```

#### 场景四：大表加索引

```sql
-- 生产环境不建议直接 ALTER，会锁表
-- ❌ ALTER TABLE orders ADD INDEX idx_xxx (col);

-- ✅ pt-online-schema-change（Percona Toolkit）
-- 原理：创建影子表 → 复制数据 → 重命名，锁表时间极短
pt-online-schema-change --alter "ADD INDEX idx_xxx(col)" D=db,t=orders
```

### 1.4 SQL 写法优化

#### 大偏移量分页

```sql
-- ❌ 慢（offset 越大越慢，前面的数据也要扫描）
SELECT * FROM orders ORDER BY id LIMIT 1000000, 20;

-- ✅ 方案一：基于主键的游标分页（推荐）
SELECT * FROM orders WHERE id > 1000000 ORDER BY id LIMIT 20;

-- ✅ 方案二：先取主键再关联
SELECT * FROM orders 
INNER JOIN (SELECT id FROM orders ORDER BY id LIMIT 1000000, 20) t 
ON orders.id = t.id;
```

#### JOIN 优化

```sql
-- ❌ 小表驱动大表？错了，应该是小结果集驱动大结果集
-- ✅ 先用 WHERE 过滤，再 JOIN
SELECT o.*, u.name
FROM orders o
JOIN users u ON o.user_id = u.id
WHERE o.created_at >= '2024-01-01';  -- 先在 orders 上过滤

-- ✅ JOIN 字段建索引：o.user_id 和 u.id 都要有索引
```

#### 避免 SELECT *

```sql
-- ❌ 全字段返回 + 无法用覆盖索引
SELECT * FROM orders;

-- ✅ 只取需要的字段
SELECT id, amount, created_at FROM orders WHERE user_id = 100;
```

#### IN vs EXISTS

```sql
-- IN: 外层表小、子查询结果集大时用
SELECT * FROM orders WHERE user_id IN (SELECT id FROM users WHERE vip = 1);

-- EXISTS: 外层表大、子查询结果集小时用
SELECT * FROM orders o WHERE EXISTS (
    SELECT 1 FROM users u WHERE u.id = o.user_id AND u.vip = 1
);
```

### 1.5 表结构优化

| 优化点 | 说明 |
|--------|------|
| **字段选最小类型** | `TINYINT` 代替 `INT`（status 只有 0-5） |
| **定长优于变长** | `CHAR` 代替 `VARCHAR`（固定长度数据如 MD5） |
| **NOT NULL + DEFAULT** | 避免 NULL 带来的索引额外开销 |
| **垂直拆分** | 大字段（TEXT/BLOB）拆到附表，减少主表 IO |
| **水平拆分** | 按时间/ID 取模分表 |
| **归档冷数据** | 3 个月前的数据迁移到归档表 |

### 1.6 MySQL 配置优化

```ini
# InnoDB Buffer Pool — 最重要的参数，设为物理内存的 60-80%
innodb_buffer_pool_size = 8G

# 刷盘策略 — 数据安全性 vs 性能
innodb_flush_log_at_trx_commit = 2  # 每秒刷一次（性能高，丢 1 秒数据）

# redo log 大小 — 大的 redo log 减少 checkpoint 频率
innodb_log_file_size = 512M

# 连接数
max_connections = 500

# 慢查询日志
slow_query_log = ON
long_query_time = 2
```

### 1.7 各场景优化速查

| 场景 | 典型问题 | 优化方向 |
|------|---------|---------|
| **点查慢** | `WHERE id = ?` 慢 | 确认走主键、Buffer Pool 命中率 |
| **范围查慢** | `WHERE time BETWEEN` | 时间字段建索引、考虑分区表 |
| **分页慢** | `LIMIT 100000, 20` | 游标分页、延迟关联 |
| **JOIN 慢** | 多表联查 | JOIN 字段加索引、小结果集驱动 |
| **排序慢** | `ORDER BY` + `LIMIT` | 联合索引覆盖排序字段 |
| **COUNT 慢** | `COUNT(*)` 大表 | 用估算值、汇总表、Redis 计数器 |
| **写入慢** | 批量 INSERT | 批量提交、关 binlog（可接受时） |
| **DDL 慢** | `ALTER TABLE` | pt-online-schema-change |

---

## 2. MySQL 如何实现 MVCC

### 2.1 什么是 MVCC

MVCC（Multi-Version Concurrency Control）多版本并发控制，是 InnoDB 实现**非锁定一致性读**的核心机制。它在 **READ COMMITTED** 和 **REPEATABLE READ** 隔离级别下工作。

**一句话：** 每行数据有多个历史版本，事务根据自己的"视角"看到对应的版本，读写不互斥。

### 2.2 三个隐藏列

InnoDB 每行数据有 3 个隐藏列：

```
┌──────────────────────────────────────────────────────────┐
│  可见的列           │              隐藏列               │
├──────────────────────────────────────────────────────────┤
│  id  │ amount │ ... │ DB_TRX_ID │ DB_ROLL_PTR │ DB_ROW_ID │
├──────────────────────────────────────────────────────────┤
│  主键列             │ 最近修改 │ 回滚指针    │ 行 ID    │
│  业务字段           │ 的事务 ID │ (指向 undo) │ (无主键时) │
└──────────────────────────────────────────────────────────┘
```

| 隐藏列 | 大小 | 作用 |
|--------|------|------|
| `DB_TRX_ID` | 6 字节 | 最后修改该行的事务 ID |
| `DB_ROLL_PTR` | 7 字节 | 指向 undo log 中上一版本的指针 |
| `DB_ROW_ID` | 6 字节 | 单调递增行 ID（仅在无主键时存在） |

### 2.3 Undo Log — 版本链

每次 UPDATE，InnoDB 不会覆盖原数据，而是：
1. 把旧版本写入 Undo Log
2. 用 `DB_ROLL_PTR` 串成版本链
3. 修改当前行的 `DB_TRX_ID`

```
事务 T100: INSERT (id=1, amount=100)
  [amount=100, DB_TRX_ID=100, roll_ptr→NULL]

事务 T200: UPDATE SET amount=200
  当前行: [amount=200, DB_TRX_ID=200, roll_ptr→●]
                                             │
  Undo Log: [amount=100, DB_TRX_ID=100, roll_ptr→NULL]  ←●

事务 T300: UPDATE SET amount=300
  当前行: [amount=300, DB_TRX_ID=300, roll_ptr→●]
                                             │
  Undo Log: [amount=200, DB_TRX_ID=200, roll_ptr→●]
                                             │
  Undo Log: [amount=100, DB_TRX_ID=100, roll_ptr→NULL]  ←●
```

### 2.4 ReadView — 决定可见性

事务执行快照读时，生成一个 ReadView：

```c
struct ReadView {
    trx_id_t m_low_limit_id;   // 当前未提交的最小事务 ID
    trx_id_t m_up_limit_id;    // 下一个将要分配的事务 ID
    trx_id_t m_creator_trx_id; // 创建该 ReadView 的事务 ID
    ids_t    m_ids;            // 当前活跃事务 ID 集合
};
```

**可见性判断（版本链上找到第一个可见的版本）：**

```
对版本链上的每个版本 (trx_id)：

1. trx_id == m_creator_trx_id → ✅ 可见（自己改的）
2. trx_id < m_low_limit_id     → ✅ 可见（已提交）
3. trx_id >= m_up_limit_id     → ❌ 不可见（未来的事务）
4. trx_id in m_ids             → ❌ 不可见（活跃未提交）
5. 否则                        → ✅ 可见（已提交）
```

### 2.5 RC vs RR — ReadView 的时机差异

| 隔离级别 | ReadView 生成时机 | 效果 |
|---------|-----------------|------|
| **READ COMMITTED** | 每次快照读都生成新的 ReadView | 能看到其他事务已提交的修改 |
| **REPEATABLE READ** | 第一次快照读时生成，事务内复用 | 事务期间看到的数据一致 |

```sql
-- 示例：RC vs RR 的差异
-- Session A                        Session B
BEGIN;                              BEGIN;
SELECT amount FROM t WHERE id=1;    -- A 读到 100
                                    UPDATE t SET amount=200 WHERE id=1;
                                    COMMIT;
SELECT amount FROM t WHERE id=1;    -- A:
                                    -- RC: 读到 200（新 ReadView）
                                    -- RR: 读到 100（复用旧 ReadView）
```

### 2.6 当前读 vs 快照读

| 类型 | SQL 语句 | 读什么 |
|------|---------|--------|
| **快照读** | 普通 `SELECT` | ReadView 版本链上的历史版本 |
| **当前读** | `SELECT ... FOR UPDATE`、`UPDATE`、`DELETE` | 最新已提交版本 |

当前读会加锁（Record Lock / Gap Lock / Next-Key Lock），走的是锁机制而非 MVCC。

```sql
-- 快照读（MVCC）
SELECT * FROM orders WHERE id = 1;

-- 当前读（锁）
SELECT * FROM orders WHERE id = 1 FOR UPDATE;
UPDATE orders SET status = 'done' WHERE id = 1;
```

### 2.7 Purge 线程 — 清理旧版本

Undo Log 版本链不会无限增长。Purge 线程定期清理那些不再被任何 ReadView 需要的旧版本。

### 2.8 MVCC 总结图

```
                    ┌───── 事务 A (RR) ─────┐
                    │   ReadView (首次快照)  │
                    │   m_ids = [B, C]      │
                    │   看到 trx_id < 100 版本 │
                    └────────────────────────┘

数据库行 (id=1)
  ┌─────────────────────────────────────────────────────┐
  │ 当前版本: amount=300, trx_id=300 (事务 D 未提交)     │
  │   ↕ DB_ROLL_PTR                                     │
  │ 历史版本: amount=200, trx_id=200 (事务 C 活跃)       │
  │   ↕ DB_ROLL_PTR                                     │
  │ 历史版本: amount=100, trx_id=100 (已提交) ✅  A 可见  │
  └─────────────────────────────────────────────────────┘
```

---

## 3. MySQL 为什么单表数据过千万就会慢

### 3.1 核心问题不是"1000 万"，而是 B+Tree 层高

InnoDB 的主键索引是 B+Tree。关键指标是**树的高度**——每多一层就多一次磁盘 IO。

```
B+Tree 每页 16KB
主键 BIGINT (8 字节) + 指针 (6 字节) = 14 字节/条

每页约存储: 16KB × 1024 / 14B ≈ 1170 个索引项

│ 层高 │  约数据行数 │ 磁盘 IO 次数 │
│  1   │   ~1,170   │     1 次      │
│  2   │ ~1,170² ≈ 137 万 │   2 次   │
│  3   │ ~1,170³ ≈ 16 亿  │   3 次   │ ← 实测：~2000 万行，层高 3
│  4   │ ~1,170⁴ ≈ 1.8 万亿│  4 次   │
```

**结论：** 1000 万不是硬上限。数据行越长（每页存的行越少），树越早变高。2000 万行可能才到层高 3，而 500 万行但行很大时层高已经 3。

### 3.2 真正的性能瓶颈

#### 瓶颈 1：B+Tree 层高增加 → 磁盘 IO 翻倍

```
100 万行 (层高 2):   2 次 IO / 次查询
1000 万行 (层高 3):  3 次 IO / 次查询 ← 性能骤降 33%
```

每多一层，**所有**主键查询都多一次 IO。

#### 瓶颈 2：Buffer Pool 装不下 → 大量磁盘读

```
innodb_buffer_pool_size = 8G
单表 1000 万行 × 每行 1KB = 10GB 数据
10GB > 8GB → Buffer Pool 命中率断崖下降
```

一旦热点数据超出内存，每次读都可能触发磁盘 IO（机械盘 10ms，SSD 0.1ms）。

#### 瓶颈 3：B+Tree 分裂频繁 → 写入变慢

数据量大 → 页分裂更频繁 → 产生更多磁盘 IO 和碎片。

#### 瓶颈 4：索引维护开销

每个二级索引都是一棵独立的 B+Tree。写入一行数据需要同时更新主键索引 + 所有二级索引。

```
1 个主键索引 + 5 个二级索引
INSERT 1 行 → 更新 6 棵 B+Tree
```

#### 瓶颈 5：锁竞争加剧

大范围扫描持锁时间更长，并发写入时的行锁/间隙锁冲突概率增加。

#### 瓶颈 6：统计信息不准

InnoDB 通过采样估算行数。表越大，采样比例越低，统计信息越不准确 → 优化器选错索引。

### 3.3 什么时候会慢？（按行数）

```
单表行数            表现
────────────────────────────────────────
< 100 万           基本无感知
100 万 ~ 500 万     索引良好时仍然很快
500 万 ~ 2000 万    层高升到 3，范围查询开始变慢
2000 万 ~ 5000 万   Buffer Pool 压力明显，写入变慢
> 5000 万           强烈建议分库分表
```

**但这不是绝对的。** 行的大小是关键变量：
- 行宽 100 字节 → 2000 万行仍可接受
- 行宽 2KB → 500 万行就开始吃力

### 3.4 解决方案

#### 方案一：水平拆分（分表）

```sql
-- 按时间分表
orders_2024_01, orders_2024_02, ...

-- 按 ID 取模分表
orders_0, orders_1, orders_2, ..., orders_15
-- 路由: table = orders_${id % 16}
```

| 框架 | 说明 |
|------|------|
| ShardingSphere | 中间件，对业务透明 |
| MyCat | 老牌分库分表中间件 |
| 应用层路由 | 灵活但业务代码侵入 |

#### 方案二：分区表

```sql
-- 按时间范围分区（MySQL 原生支持）
ALTER TABLE orders PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

优点：对业务 SQL 透明。缺点：分区裁剪依赖 SQL 写法，跨分区查询仍慢。

#### 方案三：冷热分离

```
热数据（近 3 个月）→ orders 表（SSD，全量索引）
冷数据（历史）     → orders_archive 表（HDD/对象存储，精简索引）

查询优先查热表，未命中再查冷表
```

#### 方案四：汇总表/物化视图

```sql
-- 不必每次 COUNT(*)，定时汇总
CREATE TABLE orders_daily_summary (
    date DATE,
    total_amount DECIMAL(12,2),
    order_count INT,
    PRIMARY KEY (date)
);

-- 定时任务：每小时更新一次
INSERT INTO orders_daily_summary
SELECT DATE(created_at), SUM(amount), COUNT(*)
FROM orders WHERE created_at >= CURDATE()
GROUP BY DATE(created_at)
ON DUPLICATE KEY UPDATE total_amount=..., order_count=...;
```

#### 方案五：读写分离 + 缓存

```
写入 → 主库
读取 → 从库 + Redis 缓存
```

### 3.5 速查表

| 症状 | 根因 | 解法 |
|------|------|------|
| 点查变慢 | 层高增加 | 分表、SSD 升级 |
| 范围查变慢 | Buffer Pool 不够 | 加大内存、冷热分离 |
| 写入变慢 | 索引多 + 页分裂 | 精简索引、批量写、分表 |
| COUNT 慢 | 全表扫描 | 汇总表、Redis 计数、估算值 |
| JOIN 慢 | 数据量大 | 冗余字段、宽表、ES 异构 |

---

> **核心认知：** 1000 万不是魔法数字，它是 B+Tree 层高从 2 升到 3 的临界区。慢的本质是 **磁盘 IO 增加 + 内存装不下 + 写入放大**。解法不是优化 MySQL，是**分而治之**——分表、分区、冷热分离、读写分离。
