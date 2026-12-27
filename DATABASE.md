# Database Design（数据库设计文档）

> 对应中文文档：[docs/架构与数据库文档.md](docs/架构与数据库文档.md)。本文件收录数据库表结构与 ER 关系。

## 四、数据库设计

数据库名：`charging_pile_db`，字符集 `utf8mb4`，共 5 张表。建库脚本见 `sql/charging_pile_db.sql`，增量升级脚本见 `sql/upgrade_v2.sql`。

### 1. t_user 用户表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | INT, 自增主键 | 用户ID |
| username | VARCHAR(50), 唯一 | 用户名 |
| password | VARCHAR(50) | 密码（演示用简化存储） |
| phone | VARCHAR(20) | 手机号 |
| balance | DECIMAL(10,2) | 账户余额（元），默认 0.00 |
| create_time | DATETIME | 创建时间，默认当前时间 |

### 2. t_pile 充电桩位表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | INT, 自增主键 | 桩位ID |
| pile_name | VARCHAR(50) | 桩位名称 |
| location | VARCHAR(100) | 安装位置 |
| pile_type | VARCHAR(10) | 类型：慢充/快充 |
| power | DECIMAL(5,1) | 功率（kW） |
| unit_price | DECIMAL(6,2) | 单价（元/度） |
| status | TINYINT | 0 空闲 / 1 占用 / 2 故障 |
| create_time | DATETIME | 创建时间 |

### 3. t_reservation 预约表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | INT, 自增主键 | 预约ID |
| user_id | INT，索引 | 用户ID |
| pile_id | INT，索引 | 桩位ID |
| start_time | DATETIME | 预约开始时间 |
| end_time | DATETIME | 预约结束时间 |
| status | TINYINT | 0 待使用 / 1 已使用 / 2 已取消 / 3 已过期 |
| create_time | DATETIME | 创建时间 |

### 4. t_order 订单表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | INT, 自增主键 | 订单ID |
| order_no | VARCHAR(32), 唯一 | 订单编号 |
| user_id | INT，索引 | 用户ID |
| pile_id | INT，索引 | 桩位ID |
| reservation_id | INT | 关联预约ID（可空） |
| start_time / end_time | DATETIME | 充电开始/结束时间 |
| energy | DECIMAL(6,2) | 充电量（度） |
| unit_price | DECIMAL(6,2) | 单价（元/度） |
| service_fee | DECIMAL(6,2) | 服务费（元） |
| amount | DECIMAL(10,2) | 订单金额（元） |
| status | TINYINT | 0 待支付 / 1 已支付 / 2 已完成 / 3 已取消 |
| create_time | DATETIME | 创建时间 |

### 5. t_billing 计费表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | INT, 自增主键 | 计费ID |
| order_id | INT，索引 | 订单ID |
| pile_id | INT，索引 | 桩位ID |
| start_time / end_time | DATETIME | 开始/结束时间 |
| duration_min | INT | 充电时长（分钟） |
| energy | DECIMAL(6,2) | 充电量（度） |
| unit_price | DECIMAL(6,2) | 单价（元/度） |
| service_fee | DECIMAL(6,2) | 服务费（元） |
| amount | DECIMAL(10,2) | 计费金额（元） |
| create_time | DATETIME | 创建时间 |

## 五、实体关系（ER 概览）

```
t_user 1 ── N t_reservation   一个用户多条预约
t_user 1 ── N t_order         一个用户多条订单
t_pile 1 ── N t_reservation   一个桩位多条预约
t_pile 1 ── N t_order         一个桩位多条订单
t_pile 1 ── N t_billing       一个桩位多条计费
t_order 1 ── 1 t_billing     一笔订单对应一条计费明细
t_reservation 1 ── 0..1 t_order  预约可关联后续订单
```
