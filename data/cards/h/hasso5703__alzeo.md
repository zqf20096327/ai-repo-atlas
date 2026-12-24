# hasso5703/alzeo

⭐ 306 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**把 DGX Spark/GB10 机器一键装成本地私有 AI 服务器**

一个开源安装器，通过一条命令在 NVIDIA DGX Spark 或其他 GB10 机器（ASUS、Dell、HP、Lenovo、MSI、GIGABYTE、Acer）上部署私有 AI 服务器：安装 23 个按 GPU 轮换的模型 lane，覆盖文本、视觉、图像、视频、语音、OCR 与嵌入；通过 keepalive 代理暴露 OpenAI 与 Anthropic 兼容 API；附浏览器驾驶舱查看内存占用、切换模型、运行 Agent、生成图像视频与转录。要求 DGX OS、Docker CE 与 NVIDIA Container Toolkit，磁盘占用随 lane 而定。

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

- 一条 curl 命令完成安装并自动创建 systemd 服务与开机启用
- 23 个 lane，每个在参考机上测量速度并按发布验证
- OpenAI/Anthropic 兼容 API 面向 opencode、Claude Code、LiteLLM 等客户端
- 浏览器驾驶舱可从笔记本或手机访问，实时读取统一内存

## 适用场景

- 把手头的 DGX Spark 或 GB10 主机变成纯本地推理服务器
- 给本地编码 Agent 提供不外发数据的模型 API
- 在浏览器里生成图像与视频、转录语音、读取文档

## 场景标签

`推理引擎` `图像生成` `视频生成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L42: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L46: - **Twenty-three lanes** of text, vision, images, video with sound, speech, OCR and embeddings. The engine lanes ta
> L48: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 270 --> 309
    line [273, 276, 277, 279, 280, 288, 294, 293, 297, 299, 300, 302, 303, 305, 306, 306]
```

2026-11-25 273 → 2026-12-24 306（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `03c2d8b81151` · [字段定义](../../DATASET.md)*
