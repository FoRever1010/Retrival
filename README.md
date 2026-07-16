# Retrieval Service

基于 Java 和 Spring Boot 的 PDF 检索服务。在少量文档规模下实现完整的解析、分块、索引、混合召回、重排和引用链路。

## 环境

- JDK 17+
- Maven Wrapper（无需安装 Maven）

## 运行

```bash
./mvnw spring-boot:run
```

健康检查：

```bash
curl http://localhost:8080/actuator/health
```

测试：

```bash
./mvnw test
```

## 代码结构

```text
controller   HTTP 接口
service      业务流程与检索链路
repository   持久化访问
entity       持久化实体
dto          请求与响应对象
client       OCR、模型和搜索引擎客户端
config       应用配置
job          异步任务
exception    异常处理
```

## 文档

- [实施计划](docs/PLAN.md)
- [Chunk 基础概念与工程目的](docs/CHUNKING.md)
