# hasso5703/alzeo

⭐ 315 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一条命令把 DGX Spark/GB10 机器装成本地私有 AI 服务器**

面向 NVIDIA DGX Spark 及其他 GB10 设备（ASUS、Dell、HP、Lenovo 等）的开源安装器：通过 curl 脚本一键安装 systemd 服务与浏览器驾驶舱，提供 24 条文本/视觉/图像/视频/语音/OCR/嵌入模型通道，通道在 GPU 上轮流切换。每条文本通道经内置 keepalive 代理提供 OpenAI 与 Anthropic 兼容 API，供 opencode、Claude Code 等客户端接入。安装时按 digest 校验镜像与 checkpoint，并在安装结束前以真实生成验证通道。限制：仅支持 GB10 统一内存设备，需 Docker CE 与 NVIDIA Container Toolkit，磁盘占用随通道可达约 2 TB。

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

- 一条命令安装：curl 脚本部署 systemd 服务与驾驶舱
- 24 条模型通道，浏览器内 Load 切换并显示实时内存
- OpenAI 与 Anthropic 兼容 API 代理，适配 opencode/Claude Code/LiteLLM 等
- 发布前以真实生成与真实客户端验证通道

## 适用场景

- 在桌面的 DGX Spark 上自托管模型，不经云端处理提示与数据
- 为 opencode、Claude Code 等 agent 客户端提供本地 API 端点
- 用浏览器驾驶舱在笔记本或手机上生成图像与视频、转录语音
- 用 Multi-Spark 从一个驾驶舱管理 2-8 台 Spark

## 场景标签

`推理引擎` `图像生成` `视频生成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L59: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L65: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L67: - **A cockpit** in the browser, from a laptop or a phone: what holds the memory, the lanes, an Agent view, and view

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4ac66be16bf6` · [字段定义](../../DATASET.md)*
