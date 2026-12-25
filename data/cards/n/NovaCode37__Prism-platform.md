# NovaCode37/Prism-platform

⭐ 246 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NovaCode37/Prism-platform) · [官网](https://getprism.su) · 个人维护

**自托管 OSINT 平台：输入目标聚合 26 个模块的侦察结果**

自托管的开源情报（OSINT）平台，对域名、IP、邮箱、电话或用户名并行运行 26 个侦察模块（WHOIS、DNS、crt.sh、Shodan、VirusTotal、数据泄露查询、用户名搜索等），结果实时流入 WebSocket 驱动的仪表盘，含实体关系图、GeoIP 地图、0-100 OPSEC 暴露评分及 HTML/PDF/CSV/Markdown 报告导出。AI 部分是基于外部 LLM（OpenRouter 或 Groq）的发现摘要与追问聊天，需用户自备 API key，属可选功能。16/26 模块无需任何 API key，提供 CLI 无头扫描与定时重扫，MIT 许可。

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

- 26 个并行侦察模块，16 个无需 API key
- AI 摘要与追问聊天（OpenRouter/Groq，自备 key）
- 实时仪表盘：实体关系图、GeoIP 地图、OPSEC 评分
- HTML/PDF/CSV/Markdown 报告导出与扫描历史对比

## 适用场景

- 做 bug bounty 前的子域名、端口与敏感路径侦察
- 从可疑域名或邮箱入手做钓鱼调查与泄露暴露查询
- 监控品牌仿冒子域名与暗网提及并通过 webhook 通知
- 教学中作为被动侦察与威胁情报流程的自托管参考

## 场景标签

`网络安全` `网页抓取` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Self-hosted OSINT platform with 26 modules, OPSEC scoring, AI summary, and a real-time web dashboard.**
> L24: - **AI summary**: written summary of the findings, plus a chat you can ask follow-up questions in. Needs an LLM pro
> L44: - **AI**: OpenRouter (Nvidia Nemotron) or Groq (Llama-3) for summary and chat

## 星数曲线

```mermaid
xychart-beta
    title "NovaCode37/Prism-platform 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 240 --> 248
    line [241, 242, 243, 244, 245, 247, 246, 246]
```

2026-12-05 241 → 2026-12-25 246（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `c22f96c3f8b4` · [字段定义](../../DATASET.md)*
