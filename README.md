# Retrieval Service

_面向少量 PDF 的检索、引用与问答服务。_

---

## 📋 项目定位

在几本到十几本 PDF 的规模下，实现完整的文档解析、父子分块、索引、混合召回、重排、引用和问答链路。项目不追求企业级请求量，但保留任务状态、重试、幂等、评测和可观测性等工程能力。

## ⚙️ 架构边界

```mermaid
flowchart LR
    accTitle: 文档检索处理边界
    accDescr: 本服务负责文档上传、解析、分块、索引、检索和问答编排，OCR、Embedding、Rerank 和 LLM 推理由外部 API 完成。

    upload_pdf(["📥 上传 PDF"]) --> parse_pdf["⚙️ PDF 文本解析"]
    parse_pdf --> check_text{"🔍 文本层可用?"}
    check_text -->|是| build_chunks["⚙️ 父子分块"]
    check_text -->|否| call_ocr["☁️ 外部 OCR"]
    call_ocr --> build_chunks
    build_chunks --> build_index["💾 建立混合索引"]
    build_index --> serve_search(["🔍 检索与问答"])
```

| 处理阶段 | 本服务职责 | 外部推理调用 |
| --- | --- | --- |
| 文档接入 | 上传、存储和任务状态 | 无 |
| 内容解析 | 提取原生文本并判断质量 | 低质量页面调用 OCR |
| 建立索引 | 文本清洗、父子分块和索引写入 | Child Chunk 调用 Embedding |
| 执行检索 | 关键词召回、向量召回和结果融合 | 查询调用 Embedding，候选结果调用 Rerank |
| 生成回答 | 组织检索证据、引用和评测 | 检索证据调用 LLM |

所有推理能力均通过 API Key 调用外部服务，本地不运行 OCR、Embedding、Rerank 或 LLM 模型，也不需要 GPU。供应商差异通过适配接口隔离。

低质量页面的传输方式由 OCR 接口决定：支持 PDF 时直接提交 PDF 或文件地址；只接受图片时，将低质量页面单页渲染后流式上传。

## 🔧 技术栈

- Java 17、Spring Boot 4.0.7、Spring MVC
- PostgreSQL：文档元数据、Chunk 和全文检索
- pgvector：Child Chunk 向量存储和相似度检索
- Apache PDFBox
- 外部 OCR、Embedding、Rerank 和 LLM API
- Maven Wrapper、Testcontainers
- Micrometer、OpenTelemetry

在线 API 使用 Spring MVC。后台文档处理使用有界线程池，任务状态只用于运行时实时查询，当前不持久化，也不引入 Project Reactor。

第一版全部部署在同一台服务器：PostgreSQL 同时承担关系数据、全文检索和 pgvector 向量检索；应用层负责中文分词以及关键词结果与向量结果的融合。当前不部署 OpenSearch。

`pdf-parse` 仅作为独立的 PDF 解析实验项目，不是本服务的生产依赖。

## 📦 代码结构

```text
controller   HTTP 接口
service      业务流程与检索链路
repository   持久化访问
entity       持久化实体
dto          请求与响应对象
client       OCR 和模型适配客户端
config       应用配置
job          运行时异步任务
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
