# KevinChu1110/driftnet

⭐ 27 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/KevinChu1110/driftnet) · [官网](https://kevinchu1110.github.io/driftnet/) · 个人维护 · 中文 README

**群聊链接的本地收纳与摘要工具：抓取、归档、可搜索**

driftnet 是一个本地运行的链接收藏与整理工具：从群聊机器人（LINE/Slack/Discord/Telegram）、Chrome 扩展、命令行或书签导入中捕获链接，追踪到其真正指向的项目，生成分语言摘要卡片，存入带全文检索（含中文）的本地 SQLite 目录。无模型时链接仍保存（归入 Other），由 AI agent 经 MCP 补写摘要。本地优先，MIT 许可，提供 web、桌面应用与移动 PWA 形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多入口捕获：聊天机器人、Chrome 扩展、PWA 分享、CLI、HTTP
- MCP/OpenAPI/webhook 让 agent 读写同一目录
- 本地 SQLite 存储，UI 与机器人回复支持 6 种语言
- 支持无模型运行，可选 Ollama 本地模型保持处理在本地

## 适用场景

- 把群聊里转发的工具和文章自动归档成可检索卡片
- 迁移 Pocket/Omnivore/Raindrop 的旧书签并整理
- 让 AI agent 通过 MCP 搜索和写入同一份链接库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L29: and works with any model, or none.
> L164: - 🧩 **Any model or none, and it stays yours.** A free local model through Ollama, a Claude or Gemini subscription 

## 星数曲线

```mermaid
xychart-beta
    title "KevinChu1110/driftnet 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-26 27 → 2026-12-25 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ee901a8736ec` · [字段定义](../../DATASET.md)*
