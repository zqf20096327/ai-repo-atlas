# NovaCode37/Prism-platform

⭐ 248 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/NovaCode37/Prism-platform) · [官网](https://getprism.su) · 个人维护

**给安全调查员的自托管 OSINT 平台，26 模块并行扫描并出报告**

自托管 OSINT 平台：对一个域名、IP、邮箱、电话或用户名并行运行 26 个模块（WHOIS、DNS、crt.sh、Shodan、VirusTotal、漏洞数据库、50+ 与 3000+ 站点的用户名搜索等），结果经 WebSocket 实时推送到仪表盘，含 0-100 暴露风险评分、实体关系图、GeoIP 地图与 HTML/PDF/CSV/Markdown 报告导出。AI 部分为可选的 LLM 摘要与追问聊天，需自备 provider（OpenRouter 或 Groq）；16/26 模块无需 API key。Docker 一条命令部署，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个并行情报模块，16 个无需 API key
- LLM 摘要+可追问聊天，OpenRouter 或 Groq
- 0-100 OPSEC 暴露评分、实体图与 GeoIP 地图
- Firefox 扩展右键触发扫描；独立 CLI 支持 watchlist 定时重扫

## 适用场景

- 漏洞赏金里对目标域名做子域与端口侦察
- 从可疑域名/邮箱展开钓鱼调查与泄露暴露核查
- 品牌仿冒监控：watchlist 定时扫描并经 webhook 通知
- 教学场景中作为自托管的被动侦察参考实现

## 场景标签

`网页抓取` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Self-hosted OSINT platform with 26 modules, OPSEC scoring, AI summary, and a real-time web dashboard.**
> L23: - **26 modules**: WHOIS, DNS, crt.sh, Wayback Machine, Shodan, VirusTotal, AbuseIPDB, Censys, dark-web mirrors, ema
> L24: - **AI summary**: written summary of the findings, plus a chat you can ask follow-up questions in. Needs an LLM pro

## 星数曲线

```mermaid
xychart-beta
    title "NovaCode37/Prism-platform 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 240 --> 249
    line [241, 242, 243, 244, 245, 247, 246, 247, 248, 248]
```

2026-12-05 241 → 2027-01-02 248（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6c9c62b67c5a` · [字段定义](../../DATASET.md)*
