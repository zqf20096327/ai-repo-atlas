# NovaCode37/Prism-platform

⭐ 242 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/NovaCode37/Prism-platform) · [官网](https://getprism.su) · 个人维护

**自托管 OSINT 平台：26 模块并行扫描生成报告**

自托管的 OSINT 侦察平台：输入域名、IP、邮箱、电话或用户名，26 个模块（WHOIS、DNS、crt.sh、Shodan、VirusTotal、breach lookup、Blackbird、Maigret 等）并行查询，结果经 WebSocket 实时流入仪表盘，附带实体关系图、GeoIP 地图、0-100 OPSEC 暴露分与 HTML/PDF/CSV/Markdown 报告导出。AI 部分为基于 LLM 的发现摘要与追问聊天，需自行配置 LLM 提供方；16/26 模块无需 API key 即可运行。MIT 许可，支持 Docker、CLI 无头运行与 Firefox 扩展。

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

- 26 个并行侦察模块，其中 16 个无需 API key
- WebSocket 实时仪表盘：实体图、GeoIP 地图、OPSEC 暴露分
- AI 发现摘要与追问聊天（OpenRouter 或 Groq 后端，需自配）
- 单容器部署（amd64/arm64），另有 CLI watchlist 定时重扫

## 适用场景

- bug bounty 前对目标域名做被动侦察并生成可交付报告
- 从可疑域名/邮箱入手做钓鱼调查与威胁情报关联
- 品牌仿冒监控：webhook 驱动扫描检测仿冒子域名与泄露凭据
- 教学场景中作为自托管 OSINT 流水线参考实现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Self-hosted OSINT platform with 26 modules, OPSEC scoring, AI summary, and a real-time web dashboard.**
> L24: - **AI summary**: written summary of the findings, plus a chat you can ask follow-up questions in. Needs an LLM pro
> L44: - **AI**: OpenRouter (Nvidia Nemotron) or Groq (Llama-3) for summary and chat

## 星数曲线

```mermaid
xychart-beta
    title "NovaCode37/Prism-platform 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-12"]
    y-axis "stars" 240 --> 243
    line [241, 242, 242]
```

2026-12-05 241 → 2026-12-12 242（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ad0bb133b718` · [字段定义](../../DATASET.md)*
