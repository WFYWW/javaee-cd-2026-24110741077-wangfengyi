# AI 使用记录（AI_LOG）

> 项目：校园实验设备借用管理系统（LabEquipmentBorrow）
> 作者：王逢毅　学号：24110741077　班级：24软工2班　课程：Java EE 技术
> 仓库：https://github.com/WFYWW/javaee-cd-2026-24110741077-wangfengyi（main 分支）
>
> 本文件汇总个人项目全过程的 AI 使用情况：工具与范围、技术基线核查约定、逐次使用记录（prompt → AI 输出 → 人工修改 → 运行验证）、采纳与否决清单。与《实验报告》实验四～实验七中的对应记录一致，可交叉核对。

## 一、AI 工具与使用范围

| 工具 | 驱动 / 版本 | 用途 |
| --- | --- | --- |
| AutoClaw 桌面智能体 | 智谱 GLM 大模型驱动 | 会话式编程助手：工程文件读写、命令执行、浏览器验证；代码生成、报错解释、SQL（DDL/校验查询）生成、JSP 片段生成 |
| IDEA 2025.3 内置代码补全 | JetBrains | 单行 / 小块代码补全 |

**使用范围声明**

- AI 仅用于个人项目开发（自实验四起）；实验二、实验三为纯手工编码，无 AI 辅助（见对应报告技术基线声明）。
- AI 生成内容一律先经人工逐行审查与 Tomcat 9 实机运行验证，再纳入仓库；需求边界、业务规则、测试数据语义等业务决策均由人工作出。
- 配对实验（实验六）中 AI 仅辅助排查搭档项目的部署问题，未改动搭档仓库任何源码。
- 数据库脚本（`db/init.sql`、`db/upgrade-v1.1.sql`）为实验二、实验三阶段**手工编写**（实验二报告技术基线声明「无 AI 辅助，纯手工编码」），AI 未参与 SQL 脚本编写。

## 二、技术基线与 AI 输出核查约定

课程统一基线：**JavaEE8（`javax.*`）+ Tomcat 9.x + MySQL 8.x，不使用 JakartaEE**。

每次采纳 AI 生成代码前的固定核查项：

1. import 无 `jakarta.*`；无 Tomcat 10+ 配置；无 Spring Boot 3 等 JakartaEE9+ 依赖；
2. web.xml 保持 4.0 schema（javax 命名空间）；
3. 将「AI 是否建议升级 Jakarta / Tomcat10」列为每次代码生成后的固定核查项——一旦出现立即拒绝，按 JavaEE8 基线改回；
4. 样板代码与配置可参考 AI 输出，业务规则与版本兼容逐行人工核对。

## 三、逐次使用记录

### 记录 2-1　数据库脚本编写方式说明（实验二/三，无 AI）

`db/init.sql`（DDL + 演示数据）与 `db/upgrade-v1.1.sql`（增量升级）均为实验二、实验三阶段**手工编写**——实验二报告技术基线声明「无 AI 辅助，纯手工编码」，实验三同。AI 仅在实验四能力测试（记录 4-1）中演示过「SQL 生成（DDL 与校验查询）」能力，该测试产物未纳入仓库。

### 记录 4-1　AI 编程助手安装与能力测试（实验四，2026-10-08）

- **内容**：测试四类能力——①JavaEE8 代码生成（Servlet/Action/DAO 片段）②报错解释（贴异常栈定位原因）③SQL 生成（DDL 与校验查询）④JSP 片段生成（表单与标签）。
- **SQL 生成能力测试样例**（DDL 示意，能力测试演示用，非逐字存档）：

  ```sql
  -- 当时测试用 DDL：与项目 user 表同风格（自增主键 / NOT NULL / 注释 / 时间戳默认值）
  CREATE TABLE `t_demo_user` (
    `id`          INT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
    `username`    VARCHAR(50)  NOT NULL UNIQUE  COMMENT '登录名',
    `password`    VARCHAR(100) NOT NULL         COMMENT '密码',
    `create_time` DATETIME     DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间'
  ) COMMENT='能力测试演示表';
  -- 配套校验查询：SELECT COUNT(*) FROM t_demo_user WHERE username = ?;
  ```

- **结论**：样板代码与配置生成可靠；业务规则与版本兼容需逐行人工核对。
- **处置**：形成第二节核查约定，作为后续所有 AI 使用的入口规则。

### 记录 4-2　AI 代码生成练习与技术基线核对（实验四，2026-10-08）

- **prompt 摘要**：要求 AI 生成一个「受登录保护的接口片段」，明确约束使用 `javax.servlet.*` 与 Tomcat 9 兼容写法。
- **AI 输出核对**：**本次练习 AI 输出符合基线**——逐项核对：import 无 `jakarta.*`；无 Tomcat10+ 配置；无 Spring Boot 3 等 JakartaEE9+ 依赖；web.xml 保持 4.0 schema。
- **基线核对要点示例**（示意，展示如何约束与核对 AI 输出的命名空间）：

  ```java
  // ✅ 符合 JavaEE8 / Tomcat 9 基线：javax.* 命名空间
  import javax.servlet.http.HttpServlet;
  import javax.servlet.http.HttpServletRequest;
  import javax.servlet.http.HttpSession;
  import javax.servlet.annotation.WebServlet;

  // ❌ 出现即拒绝、按 JavaEE8 基线改回：jakarta.*（属 Tomcat 10+ / JakartaEE9+）
  // import jakarta.servlet.http.HttpServlet;
  ```

  ```xml
  <!-- ✅ web.xml 保持 4.0 schema（javax 命名空间），不得升级为 jakarta 侧的 5.0/6.0 -->
  <web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="4.0">
  ```

- **处置**：采纳练习产物作为基线核对样例；同时固化第二节核查约定第 3 条（AI 建议升级 Jakarta/Tomcat10 一律拒绝）。

### 记录 4-3　AI 辅助开发「用户自助注册」功能（实验四，2026-10-08，commit `2bc3488`）

**功能需求**：登录页增加「立即注册」入口；用户名 3-20 位字母/数字/下划线且全局唯一；密码 6-20 位且两次输入一致；真实姓名必填、学号选填；注册角色固定为 student（管理员仅由脚本预置）；数据库无需变更（user 表已含 role 列）。

**① prompt 摘要**

> 在 LabEquipmentBorrow（Struts2.5.33+JDBC，JavaEE8 基线）中新增用户自助注册：入口在登录页；字段校验按上述规则；注册成功回登录页并提示；不修改表结构；给出 Action/DAO/struts.xml/JSP 四层改动。

**② AI 输出（文件清单与关键代码）**

- 新增 `RegisterAction.java`（字段校验 `validateInput` + `findByUsername` 唯一性检查 + `insert` 落库）；
- `UserDao` 新增 `findByUsername` 与 `insert`（含 `RETURN_GENERATED_KEYS`）；
- `struts.xml` public 包新增 `register` / `register-save` 两个 action（免登录）；
- `register.jsp` 表单（s:textfield + s:fielderror）；`login.jsp` 增加「立即注册」链接。

校验核心输出（AI 生成、人工微调后采纳）：`USERNAME_PATTERN = ^[A-Za-z0-9_]{3,20}$`，逐字段 addFieldError。

**③ 人工修改（3 处，均记录理由）**

| # | 修改 | 理由 |
| --- | --- | --- |
| a | 补充「姓名最长 50 字、学号最长 20 位」的超长校验 | AI 初稿只校验了空与非空，超长输入会触发数据库层截断或异常 |
| b | 注册成功改用 redirect 到 `login.jsp?registered=1` 传递成功状态 | 避免为一次性提示引入 session 状态 |
| c | 统一校验文案措辞与标点 | 与系统既有提示风格一致 |

**④ 运行验证**：本机 Tomcat 9 实际执行注册全流程——表单校验失败回显、成功跳转、重复注册拒绝、新账号可登录（报告图 4-1～4-3）。

**处置**：采纳（修改后），独立 commit `2bc3488` 入库。

### 记录 5-1　AI 生成借用/归还事务代码的三层审查（实验五，2026-10-15）

- **对象**：AI 生成的借用落库（BorrowRecordDao.createBorrow）与归还代码。
- **三层审查（正确性 / 安全性 / 可维护性）后修改形成最终版**：
  1. 借用落库改为事务：`conn.setAutoCommit(false)`，「插借用记录 + 更新设备状态」两步同事务；
  2. 设备状态更新改为**条件更新**：`UPDATE equipment SET status='借出' WHERE id=? AND status='在库'`；
  3. 校验影响行数：`updated != 1`（设备刚被他人借走）→ `conn.rollback()` 整体回滚，返回失败；否则 `conn.commit()`。
- **处置**：采纳并修改（≥2 处，超额完成报告要求），防并发抢占与脏数据。

### 记录 5-2　AI 部署建议的有用/不适用判定（实验五，2026-10-15）

| AI 建议 | 判定 | 处置 |
| --- | --- | --- |
| 用 systemd unit 托管 Tomcat（Restart=on-failure + 开机自启） | **有用，采纳** | 已在 Ubuntu VM 落地：`sudo systemctl restart tomcat` 可用，开机自启生效 |
| Ubuntu `apt install mysql-server` 后默认可用 root 免密登录本机库 | **不适用，否决** | 与本项目需要密码认证（root@localhost + 密码，供 JDBC 连接）冲突：auth_socket 免密反而连不上。依据 `mysql.user` 表 plugin 列实测判断，改用 `ALTER USER` 显式设置 caching_sha2_password 密码 |

**部署问题排查 prompt 摘要**（按实验五记录还原要点，非逐字存档；部署环境为 VirtualBox Ubuntu 24.04 本地等价实现云服务器流程）：

1. 「Ubuntu 24.04 上 Tomcat 9 每次重启都要手动执行 startup.sh，如何用 systemd 托管并开机自启？」→ AI 建议配置 systemd unit（`Restart=on-failure` + `WantedBy=multi-user.target`），已落地：`sudo systemctl restart tomcat` 可用、开机自启生效（对应上表第 1 行采纳）；
2. 「apt 安装 mysql-server 后 root 可免密登录本机库，JDBC 连接报 Access denied，怎么处理？」→ AI 一度建议沿用 auth_socket 免密（不适用，见上表第 2 行否决）；实测 `SELECT user,host,plugin FROM mysql.user` 的 plugin 列后，改用 `ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY '***'` 显式设置密码认证解决。

### 记录 6-1　搭档项目部署：容器命名空间诊断（实验六，2026-10-22）

- **现象**：Tomcat 9 部署搭档项目 music-web 报 ClassNotFoundException。
- **AI 建议**：Servlet 容器命名空间差异（javax vs jakarta），建议改用 Tomcat 10.1 + JDK 17 组合。
- **人工核对**：对方 pom.xml（jakarta.servlet-api 6.0.0 provided）与 Tomcat 官方版本页，确认成立。
- **处置**：采纳——另装 Tomcat 10.1.61 独立实例并做端口隔离（8081），两套容器并存互不污染；**不改变本人项目的 JavaEE8/Tomcat9 基线**。

### 记录 6-2　搭档项目部署：修改对方依赖适配 Tomcat 9（实验六，2026-10-22）

- **AI 建议**：把对方 jakarta 依赖改为 javax 以适配 Tomcat 9。
- **否决理由**：对方源码纪律（不改业务代码）；Hibernate 6.6 与 Jackson 在 jakarta 侧运行正常；改包名工作量大且破坏对方技术选型。

### 记录 6-3　MySQL 9 对 init.sql 的兼容风险提示（实验六，2026-10-22）

- **AI 提示**：caching_sha2_password / utf8mb4 在 MySQL 9 上的兼容风险。
- **人工核对**：连接串已含 `allowPublicKeyRetrieval=true` 与 `characterEncoding=utf8`。
- **处置**：按原脚本执行，导入与中文数据正常——AI 风险提示有价值，但需逐条对照对方文档验证，不可直接照搬。

### 记录 7-1　部署加固一：数据库配置外置为环境变量（实验七，2026-10-29，commit `b675c54`）

- **AI 建议**：`System.getenv().getOrDefault(KEY, DEFAULT)` 的「环境变量优先 + 开发默认值回退」模式。
- **兼容性判断**：`getOrDefault` 是 `java.util.Map` 的 JDK 8 API，与编译目标 1.8 完全兼容；不引入任何 JakartaEE9+/Tomcat10+ 依赖，符合课程基线。
- **落地**：`DBUtil` 的 `LABEQUIP_DB_URL` / `LABEQUIP_DB_USER` / `LABEQUIP_DB_PASSWORD` 三项改为环境变量优先。
- **双态验证**：注入错误口令 → health 立即反映 `status=degraded, db=DOWN`（图 7-1）；清除环境变量重启 → 恢复 `status=ok, db=UP`（图 7-2）。VM 部署实例同样通过。
- **处置**：采纳。

### 记录 7-2　部署加固二：新增 /health 健康检查端点（实验七，2026-10-29，commit `1c843c2`）

- **背景**：部署后只能人工「打开登录页试一下」，无法纳入验证脚本，也无法区分「应用活着但数据库不通」的半故障状态。
- **AI 参与**：端点结构建议（进程存活 + 数据库连通性 + 用户数量的 JSON 输出，健康检查自身不抛异常、降级输出）。
- **配套**：`struts.xml` 以 `struts.action.excludePattern=.*/hello,.*/health` 将端点从 Struts 分发放行（实验一排查结论复用）。
- **验证**：本机（userCount=5）与 Ubuntu 虚拟机（`{"status":"ok","db":"UP","userCount":3}`）均返回预期 JSON。
- **处置**：采纳。

## 四、采纳 / 修改 / 否决统计

| 记录 | 场景 | 处置 |
| --- | --- | --- |
| 4-1 | AI 能力测试 | 形成核查约定 |
| 4-2 | 基线生成练习 | 采纳（符合基线） |
| 4-3 | 用户自助注册 | 采纳 + 人工修改 3 处（commit 2bc3488） |
| 5-1 | 借用/归还事务 | 采纳 + 三层审查修改（事务化 / 条件更新 / 影响行数校验 / 回滚） |
| 5-2 | systemd 托管 Tomcat | 采纳 |
| 5-2 | apt MySQL root 免密 | 否决（改用 ALTER USER 显式设密码） |
| 6-1 | 容器命名空间诊断 | 采纳（搭档项目独立 Tomcat 10.1.61 实例） |
| 6-2 | 改对方 jakarta→javax | 否决 |
| 6-3 | MySQL 9 兼容提示 | 核对后按原脚本执行 |
| 7-1 | 数据库配置外置 | 采纳（commit b675c54） |
| 7-2 | /health 健康检查 | 采纳（commit 1c843c2） |

合计：采纳（含采纳后修改）8 项，否决 2 项，核对后执行 1 项。否决原因均为「与课程技术基线 / 对方源码纪律 / 实测环境冲突」，均有明确判断依据。

## 五、声明

1. 所有 AI 生成的代码均经人工逐行审查与 Tomcat 9 实机运行验证后才纳入仓库；
2. AI 不参与需求决策、评分材料撰写与提交操作；本文件与《实验报告》由本人整理撰写；
3. AI 建议与基线冲突时一律以课程基线（JavaEE8 / javax.* / Tomcat 9 / MySQL 8）为准，全过程未引入任何 JakartaEE 依赖。