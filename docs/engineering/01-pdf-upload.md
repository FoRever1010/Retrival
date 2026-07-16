# 01 PDF 上传与任务建模

_第一条可运行工程链路：接收 PDF、保存文件、创建文档记录和后台处理任务。_

---

## 🎯 目标

建立文档处理链路的入口。完成后，系统能够可靠接收一份 PDF，并返回后续查询所需的 `documentId`。

本需求只负责“文件已经进入系统”，不负责解析 PDF 内容。

## ⚙️ 处理流程

```mermaid
flowchart LR
    accTitle: PDF 上传处理流程
    accDescr: PDF 从上传和校验开始，经过流式保存和文档记录创建，最终生成待处理任务并返回文档与任务标识。

    upload_pdf(["📥 上传 PDF"]) --> validate_pdf{"🔍 文件有效?"}
    validate_pdf -->|否| reject_upload(["❌ 拒绝上传"])
    validate_pdf -->|是| store_file["💾 流式保存文件"]
    store_file --> create_document["⚙️ 创建文档记录"]
    create_document --> create_job["⚙️ 启动运行时任务"]
    create_job --> return_id(["✅ 返回 documentId"])

    classDef decision fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef failure fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    classDef success fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d

    class validate_pdf decision
    class reject_upload failure
    class return_id success
```

## 📦 领域对象

| 对象 | 职责 | 是否持久化 |
| --- | --- | --- |
| **`Document`** | 表示一份不可覆盖的 PDF，并保存文件元数据 | 是 |
| **`ProcessingJob`** | 表示当前正在执行的异步任务 | 否 |

第一版中，一条 `Document` 记录直接对应一份 PDF 文件。重新上传修改后的 PDF 时，创建新的 `Document`，不覆盖原记录，也不引入 `DocumentVersion`。

`Document.STORED` 表示物理文件已经保存成功。`ProcessingJob` 是普通 Java 运行时对象，不是 JPA Entity，也不建立数据库表。

任务只报告当前运行状态：

```text
PENDING
  -> PROCESSING
  -> COMPLETED

PROCESSING -> FAILED
```

任务执行时可以额外报告 `PARSING`、`OCR`、`CHUNKING`、`INDEXING` 等当前阶段。查询接口通过 `documentId` 找到运行中的任务对象，并直接读取当前状态；不保存任务历史，也不保证服务重启后仍能查询原任务。

## 🌐 API 范围

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| `POST` | `/api/documents` | 上传 PDF，返回 `documentId` |
| `GET` | `/api/documents/{documentId}` | 查询文档和文件信息 |
| `GET` | `/api/documents/{documentId}/status` | 实时查询当前处理状态 |

上传接口使用 `multipart/form-data`。文件内容通过输入流写入存储，不将完整文件读取为 `byte[]`。

第一版上传响应至少包含：

```json
{
  "documentId": "document-id",
  "fileName": "example.pdf",
  "processingStatus": "PENDING"
}
```

具体字段类型和错误响应格式在实现前继续细化。

## 💾 文件存储

第一版使用本地文件系统，业务层只依赖 `FileStorage` 接口：

```text
FileStorage
  -> LocalFileStorage（第一版）
  -> S3FileStorage / OssFileStorage（未来可选）
```

`Document` 保存由存储实现解释的 `storageKey`，不把操作系统绝对路径作为业务含义。这样更换对象存储时，不需要修改上传 API 和文档领域模型。

## ✅ 验收标准

- 能够流式上传并保存合法 PDF
- 能够拒绝空文件、非 PDF 文件和超过配置限制的文件
- 能够保存原始文件名、媒体类型、文件大小、内容 Hash 和存储标识
- 能够持久化并查询 `Document`
- 能够通过 `documentId` 实时查询运行中任务的状态和阶段
- `ProcessingJob` 不建立数据库表，不保存历史状态
- 上传或数据库写入失败时，不留下可被误认为成功的完整记录
- 重复请求和重复文件的处理策略有明确测试
- 上传接口、文件存储和持久化具备集成测试

## 🚫 不在本需求范围

- PDFBox 文本解析
- 页面质量判断和图片渲染
- 外部 OCR 调用
- 文本清洗和父子分块
- PostgreSQL 全文索引和 pgvector 向量索引
- Embedding、Rerank 和 LLM 调用
- `DocumentVersion` 和同一逻辑文档的多版本管理
- `ProcessingJob` 持久化、任务历史和服务重启后的任务恢复

## 📍 下一步设计

实现代码前，下一轮只细化以下内容：

1. `Document` 的持久化字段
2. `ProcessingJob` 的运行时状态和线程安全更新方式
3. 上传及状态查询 API 的请求、响应和错误码
4. 文件写入与数据库事务之间的失败补偿
5. 重复上传的 Hash 判定和幂等策略

具体操作流程：
1. 配置 PostgreSQL、pgvector 和 Flyway
2. 创建 documents 表、Document Entity 和 Repository
3. 实现 FileStorage 与本地流式存储
4. 实现 PDF 上传 Service 和 Controller
5. 再加入运行时 ProcessingJob 和状态查询
6. 最后为这条链路编写集成测试