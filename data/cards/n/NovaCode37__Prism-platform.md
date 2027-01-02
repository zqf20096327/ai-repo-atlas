# NovaCode37/Prism-platform

⭐ 249 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/NovaCode37/Prism-platform) · [官网](https://getprism.su) · 个人维护

**自托管 OSINT 侦察平台：一键汇集域名/邮箱/用户名情报并生成报告**

自托管的开源情报（OSINT）平台，输入域名、IP、邮箱、电话或用户名后并行运行 26 个模块，覆盖 WHOIS、DNS、证书透明度、Wayback、Shodan、VirusTotal、暗网镜像、凭据泄露查询、50+ 平台的用户名搜索等。结果流入实时 WebSocket 仪表盘，附带 0-100 曝光评分（OPSEC Score）、实体关系图、GeoIP 地图，可导出 HTML/PDF/CSV/Markdown 报告。可选 LLM 摘要与追问聊天需自备 OpenRouter 或 Groq 密钥；16/26 模块无需任何 API key。提供 CLI、Firefox 扩展与 webhook 回调。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个并行侦察模块，其中 16 个无需 API key
- 实时仪表盘：逐模块进度、实体图、GeoIP 地图、OPSEC 0-100 评分
- HTML/PDF/CSV/Markdown 报告导出（EN/RU/DE 本地化），UI 支持 9 种语言含中文
- 独立 CLI 支持无头扫描、定时重扫（watchlist）与历史查询

## 适用场景

- 漏洞赏金前的资产侦察：子域名、开放端口、敏感路径
- 钓鱼调查：从可疑域名/邮箱查威胁情报、泄露记录与邮件认证
- 品牌仿冒监控：webhook 驱动扫描新出现的相似子域名
- 安全意识培训：给员工生成个人曝光评分

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Self-hosted OSINT platform with 26 modules, OPSEC scoring, AI summary, and a real-time web dashboard.**
> L24: - **AI summary**: written summary of the findings, plus a chat you can ask follow-up questions in. Needs an LLM pro
> L44: - **AI**: OpenRouter (NVIDIA Nemotron 3.5 Lightning) or Groq (GPT-OSS 20B) for summary and chat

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2fd5261229a6` · [字段定义](../../DATASET.md)*
