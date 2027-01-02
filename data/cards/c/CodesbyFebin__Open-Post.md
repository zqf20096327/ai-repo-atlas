# CodesbyFebin/Open-Post

⭐ 10 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/CodesbyFebin/Open-Post) · [官网](https://codesbyfebin.github.io/Open-Post/) · 个人维护

**自托管社交媒体排程器，AI 自动填充发帖日历**

单 Node 进程加单个 SQLite 文件的自托管排程发布工具，向 X、LinkedIn、Reddit、Bluesky 和 webhook 发布内容，不需要 Redis、Temporal 或付费层。核心机制：统一编辑器带各平台字数校验与线程支持、按频道投递日志与指数退避重试、多账户环境变量前缀。Autopilot 部分按节奏时段从主题队列生成草稿，可用 OpenAI/Anthropic/Gemini/Ollama 或内置离线启发式引擎，失败时回退并记录原因。MIT 许可，约 70 MB 内存占用，提供 Docker Compose 与 npm 两种启动方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次撰写，发布到 X、LinkedIn、Reddit、Bluesky 与 webhook，附每频道投递日志
- Autopilot 以 5 种人设、节奏时段与常青主题循环填充日历
- AI 提供商可切换：OpenAI 兼容端点、Anthropic、Gemini、Ollama 本地模型或离线启发式引擎
- 凭据仅存于环境变量，数据库中不存密钥

## 适用场景

- 在自己的 VPS 或树莓派上托管多平台发帖排程
- 用主题列表让系统自动起草并按时发布内容
- 通过 webhook 将发布事件接入 n8n/Zapier 等自动化流程
- 离线环境下用启发式引擎生成模板化帖子

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A free, MIT-licensed, self-hosted social media scheduler and AI autopilot for **X, LinkedIn, Reddit, Bluesky and web
> L35: - **Autopilot when you're busy.** Give it a list of topics and a few daily time slots. It drafts posts, with an LLM
> L78: - **OpenAI** (and any OpenAI-compatible endpoint), **Anthropic**, **Google Gemini**, and **Ollama** for fully local

## 星数曲线

```mermaid
xychart-beta
    title "CodesbyFebin/Open-Post 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `10c0ad772495` · [字段定义](../../DATASET.md)*
