# hasso5703/alzeo

⭐ 314 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark/GB10 机器装成本地私有 AI 服务器**

Alzeo 是面向 DGX Spark 及其他 GB10 机器的开源安装器：一条 curl 脚本完成安装，部署 24 条固定版本并经测速验证的模型泳道（文本、视觉、图像、视频、语音、OCR、嵌入），通过 OpenAI 与 Anthropic 兼容 API 暴露给 agent 客户端，并提供浏览器驾驶舱查看内存占用、切换模型、生成图像视频与转录语音。模型全部在本地运行。要求 DGX OS、Docker CE 与 NVIDIA Container Toolkit；64 GB 版本安装适配泳道；文档提示 GB10 统一内存池耗尽可能导致死机需断电重启。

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

- 一条 curl 命令安装并启用开机自启的模型服务，安装结束前用真实生成验证泳道
- 24 条泳道覆盖文本/视觉/图像/视频/语音/OCR/嵌入，泳道轮流占用 GPU，一键切换
- OpenAI 与 Anthropic 兼容 API 经 keepalive 代理供 opencode、Claude Code 等客户端接入
- 浏览器驾驶舱实时读取统一内存占用，支持笔记本与手机访问

## 适用场景

- 把 DGX Spark 一步装成不外发数据的私有推理服务器
- 给本地编码 agent（opencode/Claude Code）提供本地模型 API 端点
- 在本地生成图像与视频、转录语音、做 OCR
- 64 GB GB10 机器上跑适配内存的模型泳道

## 场景标签

`推理引擎` `图像生成` `视频生成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L46: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L52: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L54: - **A cockpit** in the browser, from a laptop or a phone: what holds the memory, the lanes, an Agent view, and view

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 276 --> 317
    line [279, 280, 288, 294, 293, 297, 299, 300, 302, 303, 305, 306, 307, 308, 314]
```

2026-12-01 279 → 2026-12-31 314（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cc2d675eb877` · [字段定义](../../DATASET.md)*
