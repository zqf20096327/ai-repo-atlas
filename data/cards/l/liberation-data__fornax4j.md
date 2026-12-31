# liberation-data/fornax4j

⭐ 7 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/liberation-data/fornax4j) · [官网](https://fornax4j.org/) · 组织维护

**让 Java/JVM 开发者在本地 GPU 上直接调用开源生成式模型的绑定库**

通过 Java Foreign Function & Memory API（Java 22+）将 llama.cpp、stable-diffusion.cpp、acestep.cpp、yue2.cpp、whisper.cpp 等原生推理引擎绑定为普通 Java 方法调用，覆盖文本、视觉、语音、图像、歌曲生成与音频分离。权重常驻内存、token 流式回调，无 Python、无 HTTP 中间层。通过 Maven Central 分发，按平台提供 natives jar；当前无 Windows 官方构建，无 GPU 时默认拒绝运行（可用参数允许 CPU）。项目自述处于 alpha/早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 用 Java FFM API 直接绑定 llama.cpp、stable-diffusion.cpp、whisper.cpp 等原生引擎
- 支持 Vulkan（AMD/Intel/NVIDIA）后端，ROCm/CUDA/Metal 需自行构建
- jitllm 提供纯 Java 推理路径，经 TornadoVM 编译 GPU 内核
- 提供 OpenAI 兼容 API 的 server 与 jbang 一行试用命令

## 适用场景

- 在 Java 应用内嵌本地大模型对话与嵌入推理
- 用 Java 调用本地模型生成图像、歌曲或转录语音
- 发票等图像到结构化 JSON 的视觉语言模型处理

## 场景标签

`图像生成` `语音识别` `多模态` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L14: **Call open-weight models (language, vision, speech, images, songs, video) as plain Java methods, running on your G
> L46: - **Nothing in between.** A Fornax call is a native function call through Java's Foreign Function & Memory API.
> L107: Fornax is on Maven Central as `org.fornax4j`. Add an engine module (`fornax-llama`, `fornax-tts`, `fornax-sd`, `fo

## 星数曲线

```mermaid
xychart-beta
    title "liberation-data/fornax4j 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-02 3 → 2026-12-31 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `65352343b836` · [字段定义](../../DATASET.md)*
