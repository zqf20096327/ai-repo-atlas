# hasso5703/alzeo

⭐ 303 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark 变成私有 AI 服务器的安装器**

面向 NVIDIA DGX Spark 或其他 GB10 机器的开源安装器：单条命令安装并固定 22 条模型通道（文本、视觉、图像、带声视频、语音、OCR、嵌入），通道轮流占用 GPU，通过 keepalive 代理提供 OpenAI 与 Anthropic 兼容 API，供 agent 客户端与 SDK 指向本机；附带浏览器 cockpit，可在笔记本或手机查看内存占用、管理通道、生成图像视频、转录语音与读取文档。要求 Docker CE 与 NVIDIA Container Toolkit，每次发布以真实生成验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 条模型通道：文本、视觉、图像、视频、语音、OCR、嵌入，一键切换 GPU 占用
- OpenAI 与 Anthropic 兼容 API，面向 opencode、Claude Code、LiteLLM 等 agent 客户端
- 浏览器 cockpit：内存实况、通道管理、Agent 视图与图像/视频/转录视图
- 发布验证机制：镜像按 digest、checkpoint 按 revision 固定，安装结束前以真实生成证明

## 适用场景

- 在桌面 DGX Spark 上搭建数据不出机的私有模型服务
- 为本地编码 agent 提供替代云端 API 的本地端点
- 一台机器上按需切换多个已测速的大模型通道

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L30: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L36: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L38: - **A cockpit** in the browser, from a laptop or a phone: what holds the memory, the lanes, an Agent view, and view

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 268 --> 306
    line [271, 272, 273, 276, 277, 279, 280, 288, 294, 293, 297, 299, 300, 302, 303, 303]
```

2026-11-21 271 → 2026-12-20 303（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8c9d5a135d7a` · [字段定义](../../DATASET.md)*
