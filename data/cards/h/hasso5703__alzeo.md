# hasso5703/alzeo

⭐ 303 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark/GB10 机器装成本地私有 AI 服务器**

面向 DGX Spark 及 GB10 整机的开源安装器：一条命令安装、固定并验证一组本地模型服务（22 条文本/视觉/图像/视频/语音/OCR/嵌入 lane），通过 SGLang、vLLM、llama.cpp 等引擎轮转占用 GPU，并经 keepalive 代理提供 OpenAI 与 Anthropic 兼容 API，附浏览器 Cockpit 管理内存、lane 与图像/视频/转录视图。需 DGX OS、Docker CE 与 NVIDIA Container Toolkit；128 GB 机型全装约占用 1424 GB 磁盘；文档记载 GB10 统一内存陷阱。MIT 许可。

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

- 22 条模型 lane：文本、视觉、图像、视频带音、语音、OCR、嵌入，GPU 轮转加载
- OpenAI 与 Anthropic 兼容 API，指向本地盒子供 agent 客户端使用
- 浏览器 Cockpit（笔记本/手机）：内存实时读数、lane 切换、Agent 视图与图像/视频/转录
- 发布时按 digest/revision 固定并以真实生成验证

## 适用场景

- 在桌面 DGX Spark 上搭建不出网的私有模型服务
- 给 opencode、Claude Code 等 agent 客户端提供本地推理端点
- 在本地生成图像与带声音的短视频
- 用浏览器面板查看统一内存占用并切换模型 lane

## 场景标签

`图像生成` `视频生成` `OCR` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L31: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L37: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L39: - **A cockpit** in the browser, from a laptop or a phone: what holds the memory, the lanes, an Agent view, and view

## 星数曲线

```mermaid
xychart-beta
    title "hasso5703/alzeo 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 267 --> 306
    line [270, 271, 272, 273, 276, 277, 279, 280, 288, 294, 293, 297, 299, 300, 302, 303, 303]
```

2026-11-20 270 → 2026-12-19 303（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4cc1275320f8` · [字段定义](../../DATASET.md)*
