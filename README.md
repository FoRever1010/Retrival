# Retrieval Service

_由 Java 编排外部 OCR、Embedding、Rerank 和 LLM API 的 PDF 检索服务。_

---

## 📋 项目定位

在几本到十几本 PDF 的规模下，实现完整的文档解析、父子分块、索引、混合召回、重排、引用和问答链路。项目不追求企业级请求量，但保留任务状态、重试、幂等、评测和可观测性等工程能力。

## ⚙️ 架构边界

```mermaid
flowchart LR
    accTitle: Java 与外部模型边界
    accDescr: Java 主服务负责文档与检索全链路，OCR、Embedding、Rerank 和 LLM 推理由外部 API 完成，本地不加载模型。

    upload_pdf(["📥 上传 PDF"]) --> parse_pdf["⚙️ Java PDFBox 解析"]
    parse_pdf --> check_text{"🔍 文本层可用?"}
    check_text -->|是| build_chunks["⚙️ Java 父子分块"]
    check_text -->|否| call_ocr["☁️ 调用外部 OCR API"]
    call_ocr --> build_chunks
    build_chunks --> build_index["💾 建立混合索引"]
    build_index --> serve_search(["🔍 检索与问答"])
```

| Java/Spring Boot 主服务 | 外部模型 API |
| --- | --- |
| 文档上传、存储和任务状态 | OCR 推理 |
| PDFBox 原生文本解析 | Embedding 推理 |
| 文本质量判断和 OCR 路由 | Rerank 推理 |
| 文本清洗和父子分块 | LLM 推理 |
| 关键词、向量索引和混合召回 | 返回供应商响应 |
| 回答编排、引用和评测 | 不运行在本地服务器 |

所有模型均通过 API Key 调用外部服务，本地不运行 OCR、Embedding、Rerank 或 LLM 模型，也不需要 GPU。Java 通过自定义 Client 接口隔离不同供应商的请求和响应模型。

低质量页面的传输方式由 OCR 供应商接口决定：供应商接受 PDF 时直接提交 PDF 或文件地址；只接受图片时，Java 使用 PDFBox 单页渲染后流式上传。

## 🔧 技术栈

- Java 17、Spring Boot 4.0.7、Spring MVC
- PostgreSQL：文档元数据、Chunk 和全文检索
- pgvector：Child Chunk 向量存储和相似度检索
- Apache PDFBox
- 外部 OCR、Embedding、Rerank 和 LLM API
- Maven Wrapper、Testcontainers
- Micrometer、OpenTelemetry

在线 API 使用 Spring MVC。后台文档处理使用有界线程池，任务状态只用于运行时实时查询，当前不持久化，也不引入 Project Reactor。

第一版全部部署在同一台服务器：PostgreSQL 同时承担关系数据、全文检索和 pgvector 向量检索；Java 负责中文分词以及关键词结果与向量结果的融合。当前不部署 OpenSearch。

`pdf-parse` Python 项目仅作为独立的 PDF 解析实验项目，不是本服务的生产依赖。

## 📦 代码结构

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

## 🚀 运行与测试

```bash
./mvnw spring-boot:run
./mvnw test
```

健康检查：

```bash
curl http://localhost:8080/actuator/health
```

## 🔗 文档

工程设计：

- [实施计划](docs/engineering/PLAN.md)
- [01 PDF 上传与任务建模](docs/engineering/01-pdf-upload.md)

基础概念：

- [Chunk 基础概念与工程目的](docs/concepts/CHUNKING.md)
- [向量检索基础概念与技术选项](docs/concepts/VECTOR_RETRIEVAL.md)
- [图片数据、编码与内存基础](docs/concepts/IMAGE_DATA_AND_MEMORY.md)
- [VisualVM 使用指南](docs/concepts/VISUALVM.md)
