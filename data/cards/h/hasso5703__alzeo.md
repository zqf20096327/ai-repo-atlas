# hasso5703/alzeo

⭐ 294 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark/GB10 机器装成私有 AI 服务器**

面向 DGX Spark 与其他 GB10 机器的安装器：一条命令部署 19 条模型 lane（文本、视觉、图像、视频、语音、OCR、嵌入），通过 keepalive 代理提供 OpenAI 与 Anthropic 兼容 API，并附带浏览器 cockpit 管理内存占用、切换 lane、生成图像视频与转录。模型全部在本机运行，每条 lane 固定版本并在发布时经真实生成验证。要求 Docker CE 与 NVIDIA Container Toolkit，整机下载约 1424 GB，MIT 许可。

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

- 19 条实测模型 lane，一键安装并在启动时验证
- OpenAI/Anthropic 兼容 API，指向本机代理而非云端
- 浏览器 cockpit 支持手机/笔记本查看内存与生成图像视频
- 支持 128 GB 与 64 GB 两种 DGX Spark 配置

## 适用场景

- 在桌面上搭建不外发数据的私有模型服务
- 为 opencode、Claude Code 等 agent 客户端提供本地 API 后端
- 在本机生成图像、视频与语音转录
- 在 ASUS Ascent GX10 等 GB10 机器上部署 AI 服务

## 场景标签

`图像生成` `视频生成` `OCR` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L31: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L37: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L49: curl -fsSL https://get.alzeo.ai | bash

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 18 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 254 --> 297
    line [257, 258, 259, 264, 265, 267, 268, 270, 271, 272, 273, 276, 277, 279, 280, 288, 294, 294]
```

2026-11-10 257 → 2026-12-09 294（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d9ce3863da0e` · [字段定义](../../DATASET.md)*
