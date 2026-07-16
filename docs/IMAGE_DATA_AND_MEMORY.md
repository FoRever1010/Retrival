# 图片数据、编码与内存基础

_说明 PDF 页面渲染后，`BufferedImage`、PNG/JPEG、Base64 之间的关系，以及它们对内存、磁盘和网络传输的影响。_

---

## 📋 核心结论

这三个概念处在不同层次，不能互相等同：

| 形态 | 本质 | 通常位于 | 是否压缩 |
| --- | --- | --- | --- |
| **`BufferedImage`** | 可直接操作的原始像素矩阵 | JVM 内存 | 否 |
| **PNG/JPEG** | 按图片格式编码后的二进制数据 | 文件、对象存储或字节流 | 是 |
| **Base64** | 将任意二进制转换成文本的传输编码 | JSON、字符串或文本协议 | 否 |

在本项目的 OCR 链路中，它们的关系如下：

```mermaid
flowchart LR
    accTitle: 页面图片编码与传输流程
    accDescr: PDF 页面先被渲染成内存像素，再编码为 PNG 或 JPEG；压缩图片可以直接流式上传，也可以在接口要求时转换成 Base64 放入 JSON。

    pdf_page["📚 PDF 页面"] --> render_page["⚙️ PDFBox 渲染"]
    render_page --> pixel_image["💾 BufferedImage 像素"]
    pixel_image --> encode_image["⚙️ PNG 或 JPEG 编码"]
    encode_image --> binary_image["📦 压缩图片二进制"]
    binary_image --> multipart_upload["📤 Multipart 流式上传"]
    binary_image --> base64_encode["⚙️ Base64 编码"]
    base64_encode --> json_upload["📤 JSON 文本上传"]

    classDef memory fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef binary fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
    classDef transfer fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d

    class pixel_image memory
    class binary_image,base64_encode binary
    class multipart_upload,json_upload transfer
```

> 📌 **关键点：** `BufferedImage` 是图片被解码或渲染后的像素；PNG/JPEG 是图片的文件格式；Base64 只是传输二进制的一种文本表示。

## 💾 BufferedImage：内存中的原始像素

`BufferedImage` 是 Java 对内存图片的表示。它包含宽度、高度、颜色模型和像素数据，可以被 PDFBox、Java 2D 和 `ImageIO` 直接处理。Java API 将它描述为带有可访问像素数据缓冲区的图像对象。[^1]

它不是：

- Base64 字符串
- PNG/JPEG 文件
- 文件路径
- HTTP 请求体

它更接近一个二维像素矩阵：

```text
像素内存约等于：宽度 × 高度 × 每像素字节数
```

常见像素格式的粗略估算：

| 像素格式 | 常见每像素空间 | 说明 |
| --- | ---: | --- |
| 灰度 | 1 字节 | 每个像素记录一个亮度值 |
| RGB | 3 字节 | 分别记录红、绿、蓝 |
| Java `int` RGB/ARGB | 4 字节 | 常以一个 32 位整数保存一个像素 |

例如，一张 `1654 × 2339` 的页面使用每像素 4 字节时，仅像素数据大约为：

```text
1654 × 2339 × 4 = 15,474,824 字节
约 15.5 MB，或 14.8 MiB
```

实际峰值还可能包括 PDF 字体、内嵌图片解码、渲染缓存和图片编码器的工作区。因此，不能只根据 PDF 文件或 PNG 文件的磁盘大小估算渲染内存。

## 📦 PNG/JPEG：经过编码的二进制图片

PNG 和 JPEG 是图片编码格式。Java 可以通过 `ImageIO.write(...)` 将 `BufferedImage` 编码后写入文件或输出流。[^2]

- PNG 使用无损压缩，适合文字页面和线条清晰的扫描件。[^3]
- JPEG 使用有损压缩，通常文件更小，但可能在文字边缘产生压缩痕迹。[^4]
- PNG/JPEG 的文件大小取决于页面内容和编码参数，不能从像素尺寸精确推算。

下面两种写法虽然都生成 PNG，但内存特征不同：

```text
BufferedImage → 临时 PNG 文件 → InputStream 流式上传
BufferedImage → ByteArrayOutputStream → 完整 PNG byte[] 留在堆内存
```

第一种方式可以让编码结果主要落在磁盘中；第二种方式会让完整压缩图片继续占用 JVM 堆。

> 📌 **注意：** 文件在磁盘上只有几 MB，不代表它被解码成 `BufferedImage` 后仍然只占几 MB。

## 🌐 Base64：二进制的文本表示

Base64 不是图片格式，也不会压缩图片。它把二进制数据转换成一组可放入文本协议的字符。Base64 每 3 个输入字节通常编码为 4 个字符，因此编码后的内容约增加 33%，末尾还可能包含填充字符。[^5]

OCR 接口中的常见处理顺序是：

```text
BufferedImage
  → 编码为 PNG/JPEG 二进制
  → 对二进制执行 Base64 编码
  → 放入 JSON 字段
```

不应该把未压缩像素直接当作图片 Base64。正确做法通常是先生成 PNG/JPEG，再对压缩后的二进制编码。

假设压缩后的 PNG 是 3 MB：

```text
直接上传 PNG：约 3 MB，加少量 multipart 协议开销
Base64 文本：约 4 MB，再加 JSON 结构和请求编码开销
```

Base64 本身的固定体积差异主要是约 33%；更大的内存差距通常来自实现过程中同时保留的多个副本。

## ⚡ 为什么流式上传更省内存

`multipart/form-data` 并不会自动节省内存。真正起作用的是流式读取：程序每次只从文件读取一小段数据，然后立即写入 HTTP 请求，而不是一次读取完整文件。

| 上传实现 | 可能同时驻留 JVM 内存的数据 | 内存特点 |
| --- | --- | --- |
| 临时文件 + Multipart 流式上传 | `BufferedImage`、少量 I/O 缓冲 | 峰值较稳定 |
| `Files.readAllBytes` + Multipart | `BufferedImage`、完整 PNG `byte[]` | Multipart 也会占完整图片内存 |
| 普通 Base64 JSON | `BufferedImage`、PNG `byte[]`、Base64、JSON/HTTP 缓冲 | 容易产生多份完整副本 |
| 流式 Base64 | `BufferedImage`、少量编码缓冲 | 可以优化，但接口和客户端实现更复杂 |

以 15.5 MB 的 `BufferedImage` 和 3 MB 的 PNG 为例，普通 Base64 JSON 实现可能短时间同时存在：

```text
15.5 MB  BufferedImage
 3.0 MB  PNG byte[]
 4.0 MB  Base64 数据
若干 MB  JSON 序列化和 HTTP 客户端缓冲
```

具体峰值取决于 HTTP 客户端是否缓存请求体、Base64 使用 `byte[]` 还是 `String`、JSON 序列化是否再次复制，以及旧对象何时被垃圾回收。因此，Base64 并非必然消耗数倍内存，但朴素实现很容易产生这种结果。

## ⚙️ 本项目的处理原则

当前 PDF 检索服务采用以下原则控制内存：

1. 优先提取 PDF 原生文本，只把低质量页面渲染为图片
2. 一次只渲染和处理一页，初始渲染并发设为 `1`
3. 默认使用约 `200 DPI`，OCR 可以接受时优先使用灰度图
4. OCR 接口支持文件时，优先使用临时 PNG/JPEG 文件和 Multipart 流式上传
5. 只有供应商明确要求时才使用 Base64 JSON
6. 避免 `Files.readAllBytes(...)`、完整图片 `byte[]` 和 Base64 字符串同时存在
7. 上传完成后关闭流、删除临时文件，并清除对 `BufferedImage` 的引用
8. 不在日志中记录 Base64、图片二进制或完整 OCR 请求体

调用 `BufferedImage.flush()` 可以释放该图像占用的可重建资源，但它不等于立即回收全部 JVM 堆；对象何时回收仍由垃圾收集器决定。[^1]

如果以后支持 Word，为了获得稳定页码，可以先通过独立转换进程生成 PDF 文件，再复用这里的 PDF 链路。Word 转 PDF 阶段本身不需要产生 `BufferedImage`；只有后续把某个 PDF 页面渲染为 OCR 图片时，才会出现页面像素内存。

## 🔍 排查内存问题时看什么

出现内存峰值时，应分别观察：

- JVM 堆：`BufferedImage`、`byte[]`、Base64 和 JSON 请求体
- JVM 堆外内存：HTTP、压缩库或其他组件可能使用的直接缓冲区
- 子进程内存：例如未来可能引入的 LibreOffice 文档转换进程
- 操作系统页缓存：临时文件读写可能使用，可被系统回收，不等同于 JVM 内存泄漏
- 并发数：单页占用不高，但多个渲染任务并行时会近似叠加

判断是否内存泄漏，不能只看处理时内存上升。更关键的是任务完成并经过多轮垃圾回收后，基线内存是否持续抬升，以及是否仍有对象引用阻止回收。

## 🔗 参考资料

[^1]: Oracle. "BufferedImage Java SE 17 API." https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/image/BufferedImage.html

[^2]: Oracle. "ImageIO Java SE 17 API." https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/javax/imageio/ImageIO.html

[^3]: W3C. (2003). "Portable Network Graphics (PNG) Specification, Second Edition." https://www.w3.org/TR/PNG/

[^4]: ITU-T. (1992). "T.81: Digital compression and coding of continuous-tone still images." https://www.itu.int/rec/T-REC-T.81

[^5]: IETF. (2006). "RFC 4648: The Base16, Base32, and Base64 Data Encodings." https://www.rfc-editor.org/rfc/rfc4648
