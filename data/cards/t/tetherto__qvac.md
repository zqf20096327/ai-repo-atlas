# tetherto/qvac

⭐ 1,027 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/tetherto/qvac) · [官网](https://qvac.tether.io) · 组织维护

**本地运行 AI 的多语言 SDK，无需云端与 API key**

QVAC 提供在 Linux/macOS/Windows/Android/iOS 上本地运行 AI 工作负载的 SDK，覆盖 JavaScript/TypeScript、Python、Kotlin、Swift 四种客户端，能力包括文本生成、RAG、LoRA 微调、图像/视频/音乐生成、语音识别、TTS、OCR、图像分类等，按任务拆分为多个 npm 包。附带 HTTP 服务器可作本地模型提供方，其 OpenAI 兼容 API 供 OpenCode、OpenClaw 等工具接入。Kotlin 桌面构建需 JDK 17、Node.js 22、Android NDK 等环境。由 Tether 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四语言 SDK（JS/TS、Python、Kotlin、Swift）跨桌面与移动平台本地推理
- HTTP 服务器提供 OpenAI 兼容 API，可接入 OpenCode/OpenClaw 等工具
- 任务化包矩阵：RAG、LoRA 微调、Diffusion 图像/视频、ASR/TTS、OCR、VLA 等
- Python 包自包含，捆绑 QVAC worker 与 Bare runtime，无需 Node.js

## 适用场景

- 在离线或隐私敏感环境中为应用集成本地 LLM 推理
- 把本地模型通过 OpenAI 兼容接口接入现有 AI 工具链
- 在移动端（Android/iOS）构建语音助手或转录功能
- 为检索问答场景搭建本地嵌入与 rerank 流程

## 场景标签

`RAG` `语音识别` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L35: - **SDK** for building local-first AI applications and systems in JavaScript/TypeScript, Python, Kotlin, and Swift.
> L36: - **HTTP server** for using QVAC as a local model provider. Its OpenAI-compatible API lets you connect AI tools suc

## 星数曲线

```mermaid
xychart-beta
    title "tetherto/qvac 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 810 --> 1043
    line [830, 829, 830, 841, 847, 850, 857, 860, 864, 869, 897, 909, 921, 923, 927, 940, 942, 947, 966, 982, 986, 1008, 1014, 1019, 1022, 1024, 1024]
```

2026-11-28 830 → 2026-12-27 1,024（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d9dafe194c8d` · [字段定义](../../DATASET.md)*
