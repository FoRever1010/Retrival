# Retrieval Service

一个使用 Java 和 Spring Boot 构建的模块化 PDF 检索服务。目标是在较小的数据规模下，实现完整、可测试、可观测的企业级检索链路。

详细实施路线见 [docs/PLAN.md](docs/PLAN.md)。

## 当前状态

当前是第一版应用脚手架，包含：

- Spring Boot 4.0.7 Web MVC
- Jakarta Validation
- Spring Boot Actuator
- Maven Wrapper
- 优雅停机与健康检查配置
- Spring Boot 常规分层包结构
- 应用上下文测试

数据库、OpenSearch、PDFBox 和模型客户端将在对应实施阶段接入，避免脚手架在尚未确定技术细节时产生无效耦合。

## 环境要求

- JDK 17 或更高版本
- 无需全局安装 Maven

项目当前使用 Java 17，以匹配本地可用的 LTS JDK。后续可以在确定部署环境后升级到 Java 21。

## 启动

```bash
./mvnw spring-boot:run
```

服务启动后可检查：

```bash
curl http://localhost:8080/actuator/health
curl http://localhost:8080/actuator/info
```

## 测试

```bash
./mvnw test
```

## 代码分层

```text
controller   HTTP 接口与参数校验
service      业务流程与检索链路编排
repository   PostgreSQL 持久化访问
entity       持久化实体
dto          API 请求与响应对象
client       OCR、模型和搜索引擎客户端
config       Spring 与基础设施配置
job          异步任务及调度入口
exception    业务异常与统一错误处理
```

`service` 内部再按检索链路划分为 `ingestion`、`parsing`、`chunking`、`indexing`、`search`、`answer` 和 `evaluation` 子包。这样保留 Spring Boot 常规分层，同时避免把所有业务实现堆在一个 `service` 包中。
