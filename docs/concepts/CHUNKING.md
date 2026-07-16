# Chunk 基础概念与工程目的

## 粗粒度流程

```mermaid
flowchart LR
    accTitle: Chunk 检索处理流程
    accDescr: PDF 内容从解析和父子分块开始，经过 Embedding、索引、召回和排序，最终扩展父块并返回检索结果或带引用的回答。

    parse_pdf["1. 解析 PDF"] --> build_chunks["2. 生成父子 Chunk"]
    build_chunks --> generate_embedding["3. 生成 Child Embedding"]
    generate_embedding --> build_indexes["4. 建立关键词和向量索引"]
    build_indexes --> retrieve_candidates["5. 召回候选 Child Chunk"]
    retrieve_candidates --> rerank_results["6. 融合并重新排序"]
    rerank_results --> expand_parent["7. 按需扩展 Parent Chunk"]
    expand_parent --> return_result["8. 返回结果、回答和引用"]
```

## 1. Chunk 是什么

PDF 解析后得到的是连续的标题、段落和页码信息。检索系统不会把整本 PDF 作为一个搜索单元，而是将内容拆成若干可独立检索的文本片段，这些片段称为 Chunk。

分块的目的不是简单地切短文本，而是在以下目标之间取得平衡：

- 片段足够小，能够精确命中事实。
- 片段足够完整，不破坏原文语义。
- 保留章节和页码信息，能够返回原文引用。
- 为回答综合问题提供更大的上下文。

## 2. 为什么不能直接检索整篇 PDF

如果将整篇 PDF 作为一个检索单元，会产生几个问题：

- 一篇文档可能同时讨论多个主题，整体向量无法准确表示局部内容。
- 关键词命中后无法判断真正相关的是哪一段。
- 提供给 LLM 的上下文过长，成本高且噪声多。
- 只能引用整篇文档，无法定位到具体页面和段落。

如果 Chunk 过小，也会丢失上下文。例如只保留“治疗三天后恢复正常”，可能无法知道治疗对象、使用药物以及对应患者。

因此，本项目采用结构感知的父子分块，而不是单纯按照固定字符数切割。

## 3. 父子分块

项目需要同时支持精确事实检索和综合总结，因此使用两层 Chunk：

```text
Parent Chunk：第三章 治疗方案
  ├── Child Chunk 1：患者入院后使用阿司匹林……
  ├── Child Chunk 2：治疗三天后体温恢复正常……
  └── Child Chunk 3：出院后继续服药两周……
```

两层 Chunk 的职责不同：

- Child Chunk 较小，作为主要检索单元，提高精确召回能力。
- Parent Chunk 较大，保留一个章节或语义单元的完整上下文。
- Child Chunk 通过 `parentChunkId` 关联 Parent Chunk。
- `/search` 主要返回 Child Chunk。
- `/answer` 命中 Child Chunk 后，可以扩展读取 Parent Chunk，再交给 LLM。

初始建议是 Child Chunk 约 300～500 tokens，Parent Chunk 约 1000～2000 tokens。具体大小不是固定结论，需要通过检索评测调整。

## 4. Chunk 保存什么

Chunk 不只是文本，还必须保存来源和结构信息。例如：

```json
{
  "chunkId": "child-002",
  "parentChunkId": "parent-001",
  "documentId": "document-123",
  "text": "治疗三天后体温恢复正常……",
  "headingPath": ["第三章", "治疗方案"],
  "pageNumbers": [5],
  "chunkOrder": 2
}
```

第一版至少需要保存：

- `chunkId`：Chunk 唯一标识。
- `parentChunkId`：所属 Parent Chunk。
- `documentId`：来源文档。
- `text`：用于检索和展示的文本。
- `headingPath`：标题层级，例如章节和小节。
- `pageNumbers`：涉及的 PDF 实际页码。
- `chunkOrder`：在文档中的顺序。

能够识别印刷页码时，可以额外保存 `printedPageLabel`。原文定位仍以 PDF 实际页码为准。

## 5. 分块之后发生什么

### 5.1 生成 Embedding

Embedding 模型将 Child Chunk 文本转换成向量：

```text
"治疗三天后体温恢复正常"
        ↓
[0.031, -0.124, 0.087, ...]
```

向量用于表达文本语义。含义相近的查询和 Chunk，向量距离通常也比较接近。

### 5.2 建立索引

同一个 Child Chunk 进入两种检索能力：

```text
Child Chunk
  ├── 全文索引：关键词精确匹配
  └── 向量索引：语义相似匹配
```

关键词检索适合药名、诊断名称、指标和其他明确术语。向量检索可以处理不同表达，例如“退烧”和“体温恢复正常”。第一版使用 PostgreSQL 全文检索和 pgvector，不将关键词排序描述为 OpenSearch BM25。

Parent Chunk 主要作为上下文保存，第一版不要求它参与向量召回。

### 5.3 查询与排序

一次 `/search` 的处理过程是：

```text
用户问题
  → 关键词召回 Child Chunk
  → 向量召回 Child Chunk
  → 合并两组候选结果
  → Rerank 重新排序
  → 返回相关 Child Chunk 和原文引用
```

召回负责尽量不遗漏可能相关的候选结果，Rerank 负责将真正相关的候选结果排到前面。

### 5.4 扩展上下文并生成回答

`/answer` 在检索之后继续执行：

```text
命中 Child Chunk
  → 根据 parentChunkId 读取 Parent Chunk
  → 组装完整上下文
  → LLM 生成回答
  → 引用对应文档和 PDF 页码
```

这就是“小 Chunk 召回 + 大上下文回答”。

## 6. 工程目的

Chunk 层需要承担的不只是文本切割，还包括以下工程职责：

- 精确性：小片段减少无关内容对检索分数的干扰。
- 完整性：父块和标题路径补充局部片段缺少的上下文。
- 可追溯性：任何结果都能定位到文档和 PDF 页码。
- 可重建性：解析规则或 Embedding 模型变化后可以重新生成索引。
- 幂等性：同一文档重复处理时，不产生重复 Chunk。
- 可评测性：能够比较不同大小、重叠和分块规则对召回率的影响。
- 可诊断性：能够区分问题来自解析、分块、召回还是排序阶段。

## 7. 第一版边界

第一版计划：

- 按标题和段落边界进行结构感知分块。
- 过长段落才按 token 上限继续拆分。
- Child Chunk 保留父块、标题路径、顺序和页码。
- Child Chunk 建立关键词索引和向量索引。
- Parent Chunk 用于回答阶段的上下文扩展。
- Chunk 大小、重叠范围和父块扩展规则通过评测逐步确定。

第一版暂不处理图片语义和表格结构，因此图片内部内容不会单独生成 Chunk；能够提取的图注和附近正文仍可参与分块。
