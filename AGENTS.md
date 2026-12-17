# AGENTS

dove-note 是模仿小红书的 Spring Cloud Alibaba 微服务项目。README 和项目文档以中文为主。

## 仓库布局

- `backend/`：后端 Maven 多模块工程，构建命令都在此目录执行。
- `frontend/`：前端工程。
- `api/`：接口定义与接口文档。
- `docs/`：项目文档。
- `scripts/db/`：数据库脚本。

后端服务：`auth`、`user`、`note`、`comment`、`count`、`user-relation`、`kv`、`distributed-id-generator`、`data-align`、`search`、`oss`、`gateway`。
多数服务拆为 `<service>-api`（Feign 接口、DTO、服务名常量）和 `<service>-biz`（Spring Boot 应用、配置、Controller、Service、Consumer）；`auth`、`data-align`、`gateway` 等为单模块服务。`framework/` 存放共享组件。

## 构建与验证

- 需要 JDK 21。
- 根目录没有 Maven Wrapper，统一使用 `mvn`。
- 快速验证：`cd backend && mvn -DskipTests compile`
- 构建单个服务及其依赖：`cd backend && mvn -pl note/note-biz -am -DskipTests package`
- 现有测试大多为依赖外部基础设施的 Spring Boot 集成测试（Nacos、MySQL、Redis、RocketMQ 等），验证普通代码改动优先用 `compile` 或 `-DskipTests package`，不要用 `mvn test` 作为唯一验证。
- `target/`、`.flattened-pom.xml`、`.idea/` 都是生成或本地文件，不要编辑或提交。`.flattened-pom.xml` 由根 POM 的 `flatten-maven-plugin` 生成。

## 后端约定

- 服务名和模块名不再带 `happynode-` 前缀；根工程 artifactId 是 `dove-note`。新增模块沿用无前缀命名。
- Java 包名仍为 `com.danby.happynode.*`，历史数据标识（数据库名 `happynode`、`happynodeId` 字段、Redis key、MQ group/tag 等）也保留旧名。修改这些标识需要数据迁移方案，不能当作普通重命名处理。
- 内部依赖版本集中在根 `backend/pom.xml` 的 `dependencyManagement`，版本统一用 `${revision}`；父 POM 坐标是 `com.danby:dove-note:${revision}`。需要引入新的公共版本时优先加在根 POM。
- `*-api` 模块的 Feign `SERVICE_NAME` 必须与对应服务 `spring.application.name` 一致；当前服务名就是 `auth`、`user`、`note` 等无前缀名称。
- Controller 统一返回 `com.danby.happynode.framework.common.response.Response<T>`；业务错误使用各模块的 `ResponseCodeEnum`、`BusinessException` 和 `GlobalExceptionHandler`。
- 持久层使用 MyBatis：DO 放在 `domain/dataobject`，Mapper 接口放在 `domain/mapper`，SQL 放在 `src/main/resources/mapper/*.xml`；`generatorConfig.xml` 供 MyBatis Generator 使用。
- 异步链路使用 RocketMQ。修改 Topic、Consumer Group 或消息 DTO 时，要同时检查生产方、消费方和 `MQConstants`。
- 配置主要在 `src/main/resources/application.yaml`，多数业务配置通过 Nacos 导入。部分 Nacos dataId 仍是 `happynode-*` 旧名，网关路由也配置在 Nacos 中而不是仓库里；改动服务注册名或 Nacos 配置名时必须同步更新 Nacos 侧配置，否则服务调用或路由会失效。
