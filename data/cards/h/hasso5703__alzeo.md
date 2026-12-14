# hasso5703/alzeo

⭐ 299 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark/GB10 装成本地私有 AI 服务器**

Alzeo 是面向 DGX Spark 与其他 GB10 主机的开源安装器：一条命令部署 21 个预置模型通道（文本、视觉、图像、带音频视频、语音、OCR、嵌入），通道共享 GPU 轮转加载；提供 OpenAI 与 Anthropic 兼容 API 及浏览器 Cockpit 面板（内存监控、Agent 视图、图像/视频生成、语音转写、文档读取）。每次发布以摘要与真实生成验证。要求 DGX OS、Docker CE 与 NVIDIA Container Toolkit，整机磁盘占用约 1424 GB。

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

- 一条命令安装 21 个经实测的模型通道，共享 GPU 轮转加载
- OpenAI 与 Anthropic 兼容 API，配合 opencode、Claude Code 等客户端
- 浏览器 Cockpit：实时显存监控、Agent 视图、图像/视频/语音/OCR 视图
- 安装结束前以真实生成验证通道可用

## 适用场景

- 在桌面 DGX Spark 上搭建离线私有 AI 服务器
- 给 opencode/Claude Code 等编码代理提供本地模型端点
- 在本地生成图像、带音频视频并转写语音
- 按 64 GB/128 GB 内存选择适配的模型组合

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L31: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L37: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L49: curl -fsSL https://get.alzeo.ai | bash

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 264 --> 302
    line [267, 268, 270, 271, 272, 273, 276, 277, 279, 280, 288, 294, 293, 297, 299, 299]
```

2026-11-15 267 → 2026-12-14 299（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `dd3237353910` · [字段定义](../../DATASET.md)*
