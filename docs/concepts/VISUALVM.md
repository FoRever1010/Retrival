# VisualVM 使用指南

_面向本项目的 JVM 可视化观察流程，重点检查 PDF 页面渲染、图片编码和 Base64 传输期间的内存变化。_

---

## 📋 使用目标

VisualVM 是用于观察和排查 Java 应用运行情况的图形化工具，可以连接本机 Java 进程，查看 CPU、堆内存、类、线程，并执行采样和 Heap Dump。[^1]

本项目主要用它回答三个问题：

- PDF 页面渲染时，`BufferedImage` 让堆内存增加了多少
- PNG `byte[]`、Base64 和 HTTP 请求体是否产生多份内存副本
- 文档处理完成并发生 GC 后，堆内存基线能否回落

```mermaid
flowchart LR
    accTitle: VisualVM 内存观察流程
    accDescr: 从启动 Spring Boot 和连接进程开始，先记录空闲基线，再执行 PDF 处理任务并观察峰值，最后比较垃圾回收后的内存基线。

    start_app(["🚀 启动 Spring Boot"]) --> open_visualvm["🔧 打开 VisualVM"]
    open_visualvm --> select_process["🔍 选择 Java 进程"]
    select_process --> record_baseline["📊 记录空闲基线"]
    record_baseline --> run_pdf_task["⚙️ 执行 PDF 任务"]
    run_pdf_task --> observe_peak["📈 观察内存峰值"]
    observe_peak --> inspect_objects["🔍 采样对象占用"]
    inspect_objects --> compare_after_gc(["✅ 比较 GC 后基线"])
```

## 🔧 安装与启动

macOS 可以通过 Homebrew 安装 GUI 版本的 VisualVM：[^2]

```bash
brew install --cask visualvm
open -a VisualVM
```

启动本项目：

```bash
./mvnw spring-boot:run
```

VisualVM 打开后，在左侧 `Local` 区域找到对应的 Spring Boot 进程并双击。先进入 `Monitor` 页面确认 CPU、Heap、Classes 和 Threads 曲线正在更新。

## ⚙️ 建议操作流程

1. 启动 Spring Boot，但暂时不提交 PDF 任务
2. 在 `Monitor` 中记录空闲状态的 Heap Used、线程数和 CPU
3. 执行一次单页 PDF 渲染，观察 Heap 曲线峰值
4. 分别测试 PNG 流式上传和 Base64 JSON，比较峰值差异
5. 打开 `Sampler` 的 Memory 采样，按占用空间查看对象
6. 连续执行多轮相同任务，观察每轮峰值是否接近
7. 任务结束后等待正常 GC；排查时也可以使用 `Perform GC` 辅助比较
8. 如果 GC 后基线持续升高，生成 Heap Dump 检查哪些对象仍被引用

`Perform GC` 只适合本地诊断，不应作为生产环境释放内存的业务方案。

## 📊 重点关注的指标

| 指标 | 在哪里看 | 重点判断 |
| --- | --- | --- |
| **Heap Used** | `Monitor` | 任务峰值以及 GC 后基线是否回落 |
| **Heap Size / Max Heap** | `Monitor` | JVM 已申请空间和最大堆之间是否有余量 |
| **CPU** | `Monitor` 或 `Sampler` | PDF 渲染和图片编码是否造成持续高负载 |
| **Live Threads** | `Monitor`、`Threads` | 后台任务线程是否持续增长或出现阻塞 |
| **Loaded Classes** | `Monitor` | 启动后是否趋于稳定，通常不是本项目首要指标 |
| **对象数量与大小** | `Sampler` → `Memory` | 哪些对象占用了主要 JVM 堆 |
| **Heap Dump 保留对象** | `Heap Dump` | 任务结束后，谁仍引用大对象并阻止回收 |

对 PDF 图片链路，优先搜索这些类或数组：

```text
java.awt.image.BufferedImage
java.awt.image.DataBufferInt
java.awt.image.DataBufferByte
int[]       VisualVM 中可能显示为 [I
byte[]      VisualVM 中可能显示为 [B
java.io.ByteArrayOutputStream
java.lang.String
```

其中 `int[]` 常用于保存 RGB/ARGB 像素，`byte[]` 可能来自灰度像素、PNG/JPEG 编码结果、Base64 字节以及 HTTP 请求缓冲。看到大数组并不等于发生泄漏，需要结合任务结束后的保留情况判断。

## 🔍 怎么解读内存曲线

正常的单页处理通常呈现锯齿形：

```text
空闲基线 → 渲染时升高 → 编码和上传时达到峰值 → GC 后接近原基线
```

下面这些现象值得进一步排查：

| 现象 | 可能原因 |
| --- | --- |
| 每处理一页就叠加一份大对象 | 页面图片或编码结果被集合、缓存、任务对象持有 |
| Base64 方案峰值明显更高 | 同时存在图片 `byte[]`、Base64 和 JSON/HTTP 副本 |
| 线程数量只升不降 | 反复创建线程池、任务阻塞或线程未退出 |
| 多轮 GC 后基线仍持续上升 | 可能存在长期引用，需要比较 Heap Dump |
| Heap 接近 Max Heap 且频繁回落 | 堆空间偏紧、并发过高或单页图片过大 |

单次任务后内存没有立即下降并不能证明泄漏，因为 JVM 不保证立刻执行 GC，也不一定马上把已申请内存归还操作系统。更可靠的判断方式是使用相同输入重复多轮，并比较 GC 后的存活对象和基线趋势。

## ⚠️ VisualVM 的观察边界

VisualVM 主要观察选中的 JVM 进程，并不能完整代表整台服务器的内存：

- VisualVM 只能观察 Spring Boot JVM，不能观察 PostgreSQL 和 pgvector 的进程内存
- 如果未来引入 OpenSearch，它是另一个 JVM，需要单独选择对应进程
- LibreOffice 等 Word 转换子进程不属于 Spring Boot JVM
- 操作系统文件页缓存不会完整体现在 JVM Heap 中
- 部分直接内存和本地库内存需要结合 Native Memory Tracking 排查
- 容器整体资源还需要结合 `docker stats` 等系统工具

因此，本项目排查图片处理问题时先看 VisualVM 的 JVM Heap；排查服务器整体内存时，再结合系统或容器指标。

## 🔗 参考资料

[^1]: VisualVM. "Documentation and Features." https://visualvm.github.io/documentation.html

[^2]: Homebrew. "visualvm Cask." https://formulae.brew.sh/cask/visualvm
