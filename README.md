# 校园实验设备借用管理系统（LabEquipmentBorrow）

Java EE 课程设计项目：Struts 2 + MySQL 的实验设备借用管理 WAR 工程。

## 新增功能（2026-11）

0. **用户自助注册**：登录页"立即注册"→ `register.action`；用户名 3-20 位字母/数字/下划线且唯一，密码 6-20 位需二次确认；注册用户角色固定为学员（管理员仅由脚本预置），数据库无需为注册做任何变更（user 表已含 role 列）。
1. **管理员 / 学员双角色**
   - 内置管理员账号 `admin / 123456`（`user.role = 'admin'`）；
   - 只有管理员可以新增 / 编辑 / 删除设备（含图片设置），普通学员操作会跳提示页；
   - 顶部导航栏显示当前用户身份徽章。
2. **设备图片**
   - `equipment.image` 字段存 webapp 下相对路径，内置 7 张演示设备实拍图（`webapp/images/equip/`）；
   - 设备列表缩略图、借用页大图、编辑页预览；
   - 管理员表单支持**上传图片**（jpg/jpeg/png/gif/webp，≤5MB，存到 `images/equip/`）或选择预设图；
   - 未设置图片的设备统一显示默认占位图 `images/equip/default.jpg`。
3. **借用记录权限**
   - 学员只能看到**自己的**借用记录（所有筛选页签均只作用于本人数据）；
   - 管理员可查看全部记录，并可通过"我的借用"页签只看自己；
   - 学员只能归还自己借的设备，管理员可代还任意记录；
   - 首页"逾期提醒 / 3 天内到期"与导航栏逾期角标同样按角色过滤（管理员=全站，学员=本人）。

## 演示账号

| 账号 | 密码 | 角色 | 用途 |
| --- | --- | --- | --- |
| admin | 123456 | 管理员 | 管理设备信息（增删改 + 图片）、查看全部借用记录 |
| zhangsan | 123456 | 学员 | 有逾期未还 → 演示"禁止再借"；只能看自己的借用记录 |
| lisi | 123456 | 学员 | 正常用户 |

## 数据库

- 库名 `lab_equip`，脚本在 `db/`，按场景二选一：
  - `init.sql`：全量初始化（**会重建整个数据库**，含 v1.1 的 role/image 字段、admin 账号、演示数据及图片路径）。
    - 何时使用：全新环境首次建库，或想把数据库重置回演示数据时；
    - 数据影响：脚本先 `DROP DATABASE` 再重建，**已有数据全部清空**。
  - `upgrade-v1.1.sql`：旧库增量升级（不清数据：加 role/image 字段、插 admin、给演示设备补图片路径）。
    - 何时使用：已按 v1.0 旧脚本建库、库里已有需要保留的数据时；
    - 数据保留策略：只执行 `ALTER TABLE` 加字段、幂等插入 admin（`WHERE NOT EXISTS`）、按设备名补图片路径，**不清空不删除任何既有数据**；重复执行会报 Duplicate column/entry，忽略即可。
    - 操作步骤（升级前先备份现有数据）：
      1. 备份：`mysqldump -u root -p lab_equip > lab_equip_backup.sql`；
      2. 执行升级：`mysql -u root -p --default-character-set=utf8mb4 < db/upgrade-v1.1.sql`；
      3. 核对：执行脚本末尾自带的验证 SELECT，确认 `user.role` / `equipment.image` 字段与 admin 账号已就位。

```bash
mysql -u root -p --default-character-set=utf8mb4 < db/init.sql
# 或旧库升级：
mysql -u root -p --default-character-set=utf8mb4 < db/upgrade-v1.1.sql
```

## 构建与运行

```bash
# 完整命令示例（本机 Maven 3.9.9 位于 D:\maven\apache-maven-3.9.9\bin）
D:\maven\apache-maven-3.9.9\bin\mvn.cmd -DskipTests package
# Maven 已配置 PATH 时可用通用命令
mvn -DskipTests package        # 产物 target/labequip.war，访问路径 /labequip/
```

- 本机调试：IDEA 配置 Tomcat 9（部署 context `/labequip`）；
- 服务器部署：把 `labequip.war` 放入 Tomcat `webapps/`（Ubuntu 虚拟机为 `/opt/tomcat/webapps/`）。

## 实验报告

课程实验报告存放在 [`实验报告/`](实验报告/) 目录，共 8 份 docx，与开发阶段的对应关系：

| 报告 | 开发阶段 | 对应仓库产出 |
| --- | --- | --- |
| 实验1-JavaEE8开发环境搭建与Servlet基础 | 环境搭建与原生 Servlet 端点 | servlet/HelloServlet.java、excludePattern 放行配置 |
| 实验2-JSP-Servlet MVC与JDBC CRUD实践 | 设备管理 CRUD 与三层分层 | EquipmentAction / EquipmentDao / equipment-* 页面 |
| 实验3-会话过滤器JSTL与分层重构 | 登录会话、过滤器链、标签化与公共工具收敛 | LoginInterceptor / EncodingFilter / DBUtil / BaseAction |
| 实验4-AI辅助编程入门与正式选题 | AI 基线约定 + 用户自助注册功能 | RegisterAction / UserDao.insert / register.jsp（AI_LOG 记录 4-x） |
| 实验5-核心业务闭环与首次外部部署 | 借用/归还闭环、三条业务规则、Ubuntu 虚拟机部署 | BorrowAction / BorrowRecordDao 事务 / DEPLOY.md |
| 实验6-配对编程与搭档项目首次部署 | 独立部署搭档项目 music-web（Tomcat 10.1 实例） | 部署验证记录（未合并对方源码） |
| 实验7-双向部署确认与部署加固 | 双向部署确认、配置外置与健康检查加固 | DBUtil 环境变量 / HealthServlet / 故障分支表 |
| 实验8-GitHub最终提交与课程总结 | 最终提交、文档齐套与课程总结 | 本仓库最终状态 |

## 配对部署验证

> 课程实验八要求小节：记录本项目被搭档在其环境中独立部署的证据。

- 搭档：chenlumina（GitHub 昵称 cheerchen）
- 部署环境：Windows 11 + Tomcat 9 + MySQL（搭档本机独立实例）
- 部署结果：成功
- 证据：搭档提供的部署成功截图（见本人实验七报告粘贴区）与双方互认；搭档仓库 README「配对部署验证」小节亦记录了我方对其 music-web 项目的独立部署，双向互认。

## 目录速览

```
src/main/java/com/labequip/
  action/    BaseAction(isAdmin) / Login / Dashboard / Equipment(含图片上传) / Borrow
  dao/       UserDao / EquipmentDao / BorrowRecordDao
  entity/    User(role) / Equipment(image) / BorrowRecord
  interceptor/LoginInterceptor（登录校验）
  util/      DBUtil / DateUtil / EncodingFilter
src/main/resources/struts.xml      动作映射、multipart 上限 5MB
src/main/webapp/pages/             dashboard / equipment-* / borrow-* / message
src/main/webapp/images/equip/      内置设备图片与默认占位图
db/                                init.sql / upgrade-v1.1.sql
```

> 课程演示项目：密码明文存储、图片上传保留旧文件不删除，仅用于教学演示，勿用于生产。
