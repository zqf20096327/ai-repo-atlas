# hasso5703/alzeo

⭐ 307 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark/GB10 机器装成本地私有 AI 服务器**

面向拥有 DGX Spark 或其他 GB10 机器（ASUS/Dell/HP 等）的用户，通过一条 curl 安装命令部署私有 AI 服务器：24 条实测并固定的模型通道，覆盖文本、视觉、图像、视频、语音、OCR 与嵌入，通道在 GPU 上轮流占用。经内置 keepalive 代理提供 OpenAI 与 Anthropic 兼容 API，供 agent 客户端指向本机而非云端；浏览器驾驶舱可查看实时统一内存、切换模型、本地运行编码 agent、生成图像视频与转录语音。前提为 DGX OS、Docker CE 与 NVIDIA Container Toolkit，安装前以真实生成验证通道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 条固定且逐条实测的模型通道，覆盖文本/图像/视频/语音/OCR/嵌入
- OpenAI 与 Anthropic 兼容 API，通过 keepalive 代理服务 opencode、Claude Code、LiteLLM 等客户端
- 浏览器驾驶舱：实时统一内存视图、Agent 视图、图像/视频生成与语音转录
- 发布前以真实生成与真实客户端验证通道

## 适用场景

- 用一条命令把 DGX Spark 装成本地 AI 服务器
- 本地运行编码 agent 而不依赖云服务
- 在驾驶舱生成图像、视频并转录语音
- 为开发工具接入本地 OpenAI 兼容 API

## 场景标签

`推理引擎` `编码 Agent` `图像生成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L42: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L46: - **Twenty-four lanes** of text, vision, images, video with sound, speech, OCR and embeddings. The engine lanes tak
> L48: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 274 --> 310
    line [277, 279, 280, 288, 294, 293, 297, 299, 300, 302, 303, 305, 306, 307, 307]
```

2026-11-27 277 → 2026-12-26 307（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `86a05eae53ee` · [字段定义](../../DATASET.md)*
