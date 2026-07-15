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
- 按检索链路划分的模块包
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

## 模块边界

```text
ingestion    文档导入与任务管理
parsing      PDF 解析、OCR 和页码映射
chunking     文本分块与来源信息维护
indexing     Embedding 与索引写入
retrieval    关键词/向量召回、过滤与融合
reranking    候选结果精排
generation   LLM 回答与引用组装
evaluation   检索与回答质量评测
shared       少量跨模块公共能力
```

以上模块当前在同一个 Spring Boot 进程内运行。模块之间后续通过明确接口协作，不直接共享内部实现。
