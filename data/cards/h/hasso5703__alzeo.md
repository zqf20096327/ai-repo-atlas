# hasso5703/alzeo

⭐ 306 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一键安装器：把 DGX Spark/GB10 机器装成本地私有 AI 服务器**

面向 DGX Spark 及 GB10 机器（ASUS、Dell、HP、Lenovo、MSI、GIGABYTE、Acer）的安装器，一条命令安装并校验私有 AI 服务器：22 条文本/视觉/图像/视频/语音/OCR/嵌入模型通道在 GPU 上轮流服务，通过 keepalive 代理提供 OpenAI 与 Anthropic 兼容 API，附带浏览器 Cockpit（内存监视、Agent 视图、图像/视频生成、语音转录、文档阅读）。要求 128 GB 或 64 GB 统一内存的 GB10 机器与 DGX OS、Docker CE、NVIDIA Container Toolkit；README 提示 GB10 统一内存记账缺口可能导致死机需断电重启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 条模型通道（文本/视觉/图像/视频/语音/OCR/嵌入），一个 Load 按钮切换 GPU 服务
- OpenAI 与 Anthropic 兼容 API，经 keepalive 代理供 opencode、Claude Code、LiteLLM 等客户端接入
- 浏览器 Cockpit：实时统一内存读取、Agent 视图、图像/视频生成与语音转录
- 发布前以真实生成校验通道；模型不出本机（用户自选托管模型除外）

## 适用场景

- 在桌面的 DGX Spark 上本地运行大模型而不出网
- 给 opencode/Claude Code 等 agent 客户端提供本地 API 后端
- 在浏览器里生成本地图像/视频并转录语音

## 场景标签

`推理引擎` `图像生成` `视频生成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L30: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L36: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L38: - **A cockpit** in the browser, from a laptop or a phone: what holds the memory, the lanes, an Agent view, and view

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 270 --> 309
    line [273, 276, 277, 279, 280, 288, 294, 293, 297, 299, 300, 302, 303, 305, 306]
```

2026-11-24 273 → 2026-12-23 306（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `610338259ce6` · [字段定义](../../DATASET.md)*
