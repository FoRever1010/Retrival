# 向量检索基础概念与技术选项

_说明向量检索在文档检索链路中的作用、它与关键词检索的区别，以及当前项目可选择的实现方案。_

---

## 📋 核心概念

向量检索解决的是“表达不同但语义相近”的匹配问题。

Embedding 模型会把一段文本转换成固定维度的数字数组：

```text
"心肌梗死如何治疗"
        ↓ Embedding
[0.031, -0.124, 0.087, ...]
```

文档入库时，系统为每个 Child Chunk 生成向量；查询时，使用同一个 Embedding 模型为用户问题生成查询向量。向量检索引擎再寻找距离最近的 Chunk。

```mermaid
flowchart LR
    accTitle: 文档向量检索流程
    accDescr: 文档分块经过 Embedding 后写入向量索引，用户问题使用同一模型生成查询向量，再从索引中召回语义最相近的 Child Chunk。

    document["📚 PDF 文本"] --> chunks["⚙️ 生成 Child Chunk"]
    chunks --> chunk_embedding["🧠 生成 Chunk 向量"]
    chunk_embedding --> vector_index[("💾 向量索引")]
    query(["👤 用户问题"]) --> query_embedding["🧠 生成查询向量"]
    query_embedding --> vector_search["🔍 计算向量相似度"]
    vector_index --> vector_search
    vector_search --> top_chunks(["✅ 返回 Top K Chunk"])

    classDef data fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
    classDef search fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#3b0764
    classDef result fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d

    class chunks,chunk_embedding,vector_index data
    class query_embedding,vector_search search
    class top_chunks result
```

> 📌 **关键点：** 向量不是模型回答，也不是原文摘要。它只是用于计算文本语义相似度的一组数字。

## 🔍 相似度与 Top K

向量检索通常按照相似度选出前 `K` 个候选 Chunk。常见计算方式包括：

| 方式 | 含义 |
| --- | --- |
| **余弦相似度** | 比较两个向量方向是否接近 |
| **点积** | 计算两个向量对应维度乘积之和 |
| **欧氏距离** | 计算两个向量在空间中的直线距离 |

使用哪种方式取决于 Embedding 模型的要求。系统不能只看数据库支持什么，还要与模型推荐的相似度方式保持一致。

`Top K` 只是候选数量。例如 `Top K = 20` 表示向量检索先返回最相近的 20 个 Child Chunk，后续还可以执行融合、去重和 Rerank。

## ⚙️ 向量检索与关键词检索

两者解决的问题不同：

| 检索方式 | 擅长场景 | 典型例子 |
| --- | --- | --- |
| **关键词检索** | 精确术语、药名、编号、原文短语 | `阿司匹林`、`表 2`、`ICD-10` |
| **向量检索** | 同义表达、自然语言问题、语义接近 | `退烧` 与 `体温恢复正常` |

只使用向量检索可能弱化精确词语的重要性；只使用关键词检索又可能漏掉表达方式不同的内容。因此完整链路通常会保留两条召回路径：

```text
关键词召回 ─┐
            ├─> 融合排序 -> Rerank -> 最终结果
向量召回 ───┘
```

## 📦 当前技术选项

### OpenSearch

OpenSearch 同时提供全文检索、向量检索、过滤和混合检索能力。[^1] 它适合把 BM25 关键词召回和向量召回放在同一个搜索引擎中，链路比较完整。

代价是需要额外部署和维护一个搜索服务，对当前 2 核 4 GB 单机方案的资源规划影响较大。

### PostgreSQL 与 pgvector

pgvector 为 PostgreSQL 增加向量类型、相似度查询，以及精确和近似最近邻搜索能力。[^2]

它可以让文档元数据和向量共用 PostgreSQL，减少部署组件，适合当前少量 PDF 的规模。需要额外设计中文关键词检索、关键词与向量结果融合等能力。

### 独立向量数据库

Qdrant 等独立向量数据库专门提供向量存储、相似度检索和元数据过滤能力。[^3]

这类方案适合向量检索本身是核心基础设施的系统。当前项目还需要关键词召回，单独引入它意味着仍要设计另一条关键词检索链路，因此暂不作为首选。

### Java 内存精确扫描

在 Chunk 数量很少时，也可以把向量放在 Java 内存中，逐个计算相似度并排序。这适合验证 Embedding 和相似度计算是否正确，但不具备索引持久化、过滤和企业搜索链路，不作为最终工程方案。

## 📊 选型对比

| 方案 | 主要优势 | 主要代价 | 关系型数据库影响 |
| --- | --- | --- | --- |
| **OpenSearch** | 关键词和向量能力集中 | 增加独立搜索服务 | MySQL 或 PostgreSQL 均可 |
| **PostgreSQL + pgvector** | 部署组件少 | 混合检索需更多设计 | 必须选择 PostgreSQL |
| **独立向量数据库** | 向量能力专门化 | 仍需关键词检索方案 | MySQL 或 PostgreSQL 均可 |
| **Java 内存扫描** | 最容易做功能验证 | 不适合作为最终索引 | 不决定数据库选择 |

数据库和向量检索的关系可以简化为：

```text
选择 pgvector
  -> 关系型数据库必须使用 PostgreSQL

选择 OpenSearch 或独立向量数据库
  -> 文档元数据库可以再选 MySQL 或 PostgreSQL
```

## 📍 当前选型

当前项目确定使用 **PostgreSQL + pgvector**，并与 Spring Boot 部署在同一台 2 核 4 GB 服务器上。第一版不部署 OpenSearch 或独立向量数据库。

职责划分为：

```text
PostgreSQL
  ├── 文档元数据
  ├── Parent Chunk 和 Child Chunk
  ├── PostgreSQL 全文检索
  └── pgvector 向量检索

Java
  ├── 中文分词
  ├── 发起关键词和向量查询
  ├── 融合两路候选结果
  └── 调用外部 Rerank API
```

第一版关键词检索使用 PostgreSQL 全文检索和排序能力，不宣称实现 OpenSearch 的 BM25。中文分词器、全文检索字段以及融合算法将在后续索引需求中单独设计。

选择这个方案的原因是：

- 文档只有几本到十几本，不需要搜索集群能力
- PostgreSQL 和 pgvector 共用一个数据库进程，减少单机部署组件
- 文档、Chunk 和向量可以统一备份与重建
- Java 仍保留检索接口边界，未来可以在真实需求出现时替换为 OpenSearch

后续需要通过检索评测验证：

- 中文关键词检索效果
- 向量 Top K 召回效果
- 关键词与向量融合效果
- 查询延迟和服务器资源占用

## 🔗 参考资料

[^1]: OpenSearch. "Vector search documentation." https://docs.opensearch.org/latest/vector-search/

[^2]: pgvector. "Open-source vector similarity search for Postgres." https://github.com/pgvector/pgvector

[^3]: Qdrant. "Qdrant documentation." https://qdrant.tech/documentation/
