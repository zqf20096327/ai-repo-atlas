# NovaCode37/Prism-platform

⭐ 241 · Python · MIT · 推送 2026-10-14 · [GitHub](https://github.com/NovaCode37/Prism-platform) · [官网](https://getprism.su) · 个人维护

**自托管 OSINT 侦察平台：聚合 26 个模块的资产暴露扫描与报告**

自托管的 OSINT 平台：对域名、IP、邮箱、电话或用户名并行运行 26 个侦察模块（WHOIS、DNS、证书透明度、Shodan、VirusTotal、漏洞库、用户名搜索、暗网镜像等），结果汇入实时仪表盘，输出 0-100 的 OPSEC 暴露分、实体关系图、GeoIP 地图及 HTML/PDF/CSV/Markdown 报告。26 个模块中 16 个无需 API key 即可运行；可选 AI 摘要与追问聊天需自配 LLM provider。提供 Web 仪表盘、CLI 与 Firefox 扩展，支持扫描历史对比与 webhook 回调。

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
- OPSEC 0-100 暴露评分与实体关系图、GeoIP 地图
- AI 摘要与追问聊天（需自配 OpenRouter 或 Groq）
- CLI 无头扫描、watchlist 定时重扫与 Firefox 右键扩展

## 适用场景

- 漏洞赏金项目中收集子域名、开放端口与历史敏感路径
- 钓鱼事件调查中从可疑域名追查威胁情报与泄露数据
- 品牌仿冒监测：webhook 驱动扫描新出现的仿冒子域名
- 安全意识培训中给员工生成个人暴露评分

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Self-hosted OSINT platform with 26 modules, OPSEC scoring, AI summary, and a real-time web dashboard.**
> L24: - **AI summary**: written summary of the findings, plus a chat you can ask follow-up questions in. Needs an LLM pro
> L44: - **AI**: OpenRouter (Nvidia Nemotron) or Groq (Llama-3) for summary and chat


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `543def6a3f9e` · [字段定义](../../DATASET.md)*
