# cognizant-ai-labs/agentic-web

⭐ 82 · JavaScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/cognizant-ai-labs/agentic-web) · [官网](https://worldwideagenticweb.org/) · 组织维护

**开放 agentic web 的规范与工具集：让网站可被任意 agent 访问**

Cognizant AI Labs 发起的开放 agentic web 项目，附 DevPost 黑客松。核心是一份最小可行规范：agentic 网站包含描述 agent 网络的公开 JSON、浏览器端 runtime、用户交互界面与用户自配的 LLM/密钥界面。仓库提供 agentify-website skill（由编码 agent 按步骤改造现有网站）、构建与校验脚本（Node.js 22+）、以及三个互相调用的示例站点。限制：依赖 HTTPS 托管与 CORS 配置，站点方不为 LLM 调用付费，密钥由访问者提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 JSON 配置描述 agent 网络，纯浏览器执行、无服务器端代码
- agent 网络可通过 URL 引用并调用其他网站的 agent 网络
- 用户自选 LLM 提供商与 API key，站点主机不承担调用费用
- agentify-website skill 指导编码 agent 改造任意现有网站

## 适用场景

- 把餐厅/民宿等现有网站改造成可对话下单的 agentic 网站
- 让多个网站的 agent 网络互相发现并调用对方能力
- 参加开放 agentic web 黑客松时作为起步工具与规范参考

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: An open agentic website is a public website that contains:
> L41: - Agent networks are **executed in the browser**, without any specific server-side code.
> L78: See the Quickstart guide to design an agent network in Neuro SAN Studio, build it into your website with the agenti

## 星数曲线

```mermaid
xychart-beta
    title "cognizant-ai-labs/agentic-web 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 19 --> 87
    line [24, 25, 28, 31, 35, 41, 43, 44, 45, 48, 50, 51, 52, 53, 58, 61, 64, 68, 70, 73, 79, 80, 82]
```

2026-11-19 24 → 2026-12-18 82（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f060328ef903` · [字段定义](../../DATASET.md)*
