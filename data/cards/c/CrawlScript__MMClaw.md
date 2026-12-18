# CrawlScript/MMClaw

⭐ 153 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/CrawlScript/MMClaw) · 个人维护 · 中文 README

**纯 Python 轻量多模态个人 Agent 内核，多渠道接入**

一个 100% 纯 Python 实现的自主 Agent 内核，无 C 扩展、无 Node.js、无 Docker 依赖，pip 安装即用。通过 Telegram、WhatsApp、微信、飞书、QQ Bot 等聊天渠道接收指令，执行命令、管理文件、多步任务；支持网页搜索、Playwright 浏览器自动化、技能安装（ClawHub）、持久记忆、SkillKG 技能知识图与定时任务。内置会话压缩机制控制上下文预算。作者定位为可审计的内核兼教学架构，多模型经 OAuth 或 API 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 纯 Python，无 C 扩展/Node.js/Docker 依赖
- 多渠道连接器：Telegram/WhatsApp/微信/飞书/QQ Bot/终端
- SkillKG 技能知识图与激活前安全检查
- 会话压缩：48,000 令牌阈值自动摘要历史

## 适用场景

- 在微信/Telegram 里遥控自己电脑上的 AI Agent 执行任务
- 在树莓派等轻量环境跑常驻个人助手
- 学习现代 AI Agent 内核的实现方式
- 给 Agent 安装自定义技能并管理依赖关系

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: MMClaw is a minimalist, 100% Pure Python autonomous agent kernel. While frameworks like OpenClaw offer great power,
> L35: - **Chat & Automate** — Send messages via Telegram, WhatsApp, WeChat (微信), Feishu (飞书), or QQ Bot (QQ机器人) to ask qu
> L104: - **OpenAI-Compatible**: Customizable Base URL for local or third-party engines (Ollama, LocalAI, etc.).

## 星数曲线

```mermaid
xychart-beta
    title "CrawlScript/MMClaw 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-09", "2026-12-18"]
    y-axis "stars" 150 --> 154
    line [151, 152, 153, 153]
```

2026-11-19 151 → 2026-12-18 153（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `19d19bf0d370` · [字段定义](../../DATASET.md)*
