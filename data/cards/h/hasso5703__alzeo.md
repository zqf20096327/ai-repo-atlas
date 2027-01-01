# hasso5703/alzeo

⭐ 315 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark/GB10 机器装成本地私有 AI 服务器**

面向 GB10（DGX Spark、ASUS Ascent GX10 等）机器的开源安装器：一条命令安装并验证 24 条模型通道（文本、视觉、图像、带声音的视频、语音、OCR、嵌入），通道在 GPU 上轮流加载；通过内置 keepalive 代理提供 OpenAI 与 Anthropic 兼容 API，供 opencode、Claude Code、LiteLLM 等客户端指向本地；并提供浏览器驾驶舱查看内存与通道、生成图像视频、转录语音。要求 128 GB 或 64 GB 统一内存的 GB10 机器与 DGX OS，README 提示 GB10 统一内存计数陷阱。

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

- 24 条固定版本（pinned）模型通道，驾驶舱一键切换加载
- OpenAI 与 Anthropic 兼容 API，接入 opencode/Claude Code/LiteLLM 等 agent 客户端
- 自建 GB10 Engine：基于 Mistral 的 vLLM fork 加自研 CUDA 内核与推测解码
- 安装结束前以真实生成验证通道，发布前用真实客户端实测

## 适用场景

- 把 DGX Spark 变成桌面私有 AI 服务器，数据不出机器
- 为本地编码 agent（opencode/Claude Code）提供本地 API 后端
- 在浏览器驾驶舱里生成图像、视频并转录语音

## 场景标签

`推理引擎` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L46: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L52: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L64: curl -fsSL https://get.alzeo.ai | bash

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 276 --> 318
    line [279, 280, 288, 294, 293, 297, 299, 300, 302, 303, 305, 306, 307, 308, 314, 315]
```

2026-12-02 279 → 2027-01-01 315（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c13ac141c7be` · [字段定义](../../DATASET.md)*
