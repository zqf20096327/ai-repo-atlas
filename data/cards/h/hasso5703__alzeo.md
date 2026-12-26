# hasso5703/alzeo

⭐ 307 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hasso5703/alzeo) · [官网](https://alzeo.ai) · 个人维护

**一键将 DGX Spark/GB10 主机装成本地私有 AI 服务器**

开源安装器：一条命令在 NVIDIA DGX Spark 或其他 GB10 机器（ASUS、Dell、HP、Lenovo 等）上部署私有 AI 服务器，安装固定版本的容器化服务、systemd 服务与 keepalive 代理，并提供浏览器 Cockpit 管理界面。内置 23 条模型 lane（文本、视觉、图像、带声视频、语音、OCR、嵌入），各 lane 在 GPU 上轮流运行，可从 Cockpit 加载切换；全部文本 lane 暴露 OpenAI 与 Anthropic 兼容 API。要求 DGX OS 上的 Docker CE 与 NVIDIA Container Toolkit，提示 GB10 统一内存陷阱；数据不出本机，除非主动选用 opencode 的托管模型。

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

- 一条 curl 命令完成安装并开机自启，安装结束前以真实生成验证
- 23 条已测速模型 lane：文本、视觉、图像、带声视频、语音、OCR、嵌入
- OpenAI/Anthropic 兼容 API + keepalive 代理，供 opencode、Claude Code 等客户端指向本机
- 浏览器 Cockpit：内存实时监控、lane 切换、Agent 视图与图像/视频/转录/文档功能

## 适用场景

- 把 DGX Spark 变成桌面上完全本地的模型服务
- 让 opencode/Claude Code 等 agent 客户端指向本地 API 而非云端
- 在本机生成图像与视频、转录语音、读取文档

## 场景标签

`编码 Agent` `图像生成` `视频生成` `OCR` · 领域:编码与开发

## 证据(README 行号)

> L42: Alzeo installs, pins and proves a private AI server on an NVIDIA DGX Spark, for whoever wants their models on their
> L48: - **OpenAI- and Anthropic-compatible APIs** for every text lane, through a keepalive proxy built for agent clients:
> L50: - **A cockpit** in the browser, from a laptop or a phone: what holds the memory, the lanes, an Agent view, and view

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bcda6d132c87` · [字段定义](../../DATASET.md)*
