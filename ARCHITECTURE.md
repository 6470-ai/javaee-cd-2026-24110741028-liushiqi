# System Architecture（系统架构设计文档）

> 对应中文文档：[docs/架构与数据库文档.md](docs/架构与数据库文档.md)。本文件收录总体架构、技术栈、分层包结构与关键流程。

## 一、总体架构

系统采用经典 SSM 分层架构，前后端通过 JSON 接口交互：

```
浏览器单页 HTML（webapp）
        │  HTTP / JSON
        ▼
Controller 控制层（SpringMVC）：参数接收、响应封装、全局异常处理
        ▼
Service 业务层（接口 + impl 实现）：预约冲突、计费、余额等业务规则
        ▼
DAO 数据访问层（MyBatis Mapper 接口）
        ▼
Mapper XML SQL 映射 + Druid 连接池
        ▼
MySQL 8（charging_pile_db）
```

## 二、技术栈

| 层次 | 技术 | 版本 |
|---|---|---|
| 运行环境 | Java EE 8（`javax.servlet.*`）、Tomcat 9、JDK 11 | Tomcat 9.0.123 / JDK 11.0.31 |
| 构建 | Maven（war） | 3.8.8 |
| 控制层 | Spring MVC | 5.3.20 |
| 持久层 | MyBatis + Druid | 3.5.11 / 1.2.15 |
| 数据库 | MySQL 8（utf8mb4） | 8.0.45 |
| 视图/接口 | 原生 HTML + Jackson JSON | 2.13.4 |

## 三、代码分层与包结构

```
src/main/
├── java/com/charging/
│   ├── common/Result.java              统一返回封装 {code, msg, data}
│   ├── controller/                     REST 控制器
│   │   ├── UserController.java         用户注册/登录/充值/详情
│   │   ├── PileController.java         桩位列表/新增/状态/删除
│   │   ├── ReservationController.java  预约列表/新增/取消
│   │   ├── OrderController.java        订单生成/支付/完成/取消
│   │   ├── BillingController.java      计费明细查询
│   │   ├── StatsController.java        统计总览
│   │   └── GlobalExceptionHandler.java 全局异常处理
│   ├── service/                        Service 接口
│   │   └── impl/                       Service 实现（业务规则）
│   ├── dao/                            MyBatis Mapper 接口
│   └── entity/                         实体：User / PilePosition / Reservation / ChargeOrder / Billing
├── resources/
│   ├── spring/applicationContext.xml    Spring 根容器：数据源/事务/Mapper 扫描
│   ├── spring/spring-mvc.xml            SpringMVC 容器
│   ├── mapper/*.xml                     SQL 映射
│   ├── jdbc.properties                  数据库连接配置
│   └── log4j.properties
└── webapp/
    ├── WEB-INF/web.xml                  部署描述文件、过滤器与 Servlet 声明
    └── index.html / index.jsp           单页管理界面
```

## 六、关键流程

### 1. 预约流程
1. 用户选择空闲桩位与时间段，提交预约。
2. Service 层校验桩位状态与时间段是否冲突。
3. 校验通过后写入 `t_reservation`，桩位状态置为占用；冲突则返回拦截提示。
4. 取消预约时记录置为已取消，释放桩位。

### 2. 下单计费流程
1. 生成订单时按 `电费 = 充电量 × 单价`，再加固定服务费 2.00 元，得到订单金额。
2. 写入 `t_order`，并生成对应 `t_billing` 计费明细。
3. 支付时校验用户余额：余额充足则扣款、订单置已支付；不足则拦截。
4. 订单完成后进入计费明细与统计看板。

### 3. 统计流程
- 汇总桩位数量与状态分布、订单数、累计收入、今日订单、待支付订单、热门桩位 Top3，供管理界面看板展示。

## 七、部署相关配置

- 数据库连接：`src/main/resources/jdbc.properties`，模板见 `config/jdbc.properties.example`。
- 部署方式与故障排查：见 `DEPLOY.md`。
- 工程结构与接口清单：见 `README.md`。
