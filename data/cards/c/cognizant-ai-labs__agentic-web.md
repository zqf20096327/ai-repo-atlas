# cognizant-ai-labs/agentic-web

⭐ 64 · JavaScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/cognizant-ai-labs/agentic-web) · [官网](https://worldwideagenticweb.org/) · 组织维护

**为开发者提供把网站改造为可互联 agent 网站的规范与工具**

由 Cognizant AI Lab 发起的开放 agentic web 项目：定义了「agentic 网站」的最小可行规范——公开 JSON 描述 agent 网络、浏览器内运行时、用户自配 LLM 与密钥（站点方不为 LLM 调用付费）、通过 URL 引用实现 agent 网络互相调用。仓库提供 agentify-website 技能（由编码 agent 按步骤改造任意网站）、网络构建与站点服务脚本、三个互相调用的示例站点（披萨店/民宿/游船），并配套 DevPost 黑客松。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内执行 agent 网络，JSON 配置描述、无服务器端代码
- 用户自带 LLM 密钥，站点托管方不承担调用费用
- agent 网络可经 URL 互相引用调用，含 allowed_peers 来源控制
- agentify-website 技能可让编码 agent 改造任意现有网站

## 适用场景

- 把餐厅/民宿等业务网站改造成用户可对话操作的 agent 网站
- 多个网站之间互相调用对方 agent 网络完成订购类任务
- 参加 agentic web 黑客松并从示例站点起步开发

## 场景标签

`Agent 框架` `浏览器自动化` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L31: - a publicly accessible `.json` file that describes an agent network and its capabilities
> L44: - Agent networks can reference other agent networks by URL, allowing them to call and interact with each other.
> L78: See the Quickstart guide to design an agent network in Neuro SAN Studio, build it into your website with the agenti

## 星数曲线

```mermaid
xychart-beta
    title "cognizant-ai-labs/agentic-web 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 70
    line [4, 13, 15, 17, 21, 23, 24, 25, 28, 31, 35, 41, 43, 44, 45, 48, 50, 51, 52, 53, 58, 61, 64, 64]
```

2026-11-12 4 → 2026-12-11 64（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `144201d4445f` · [字段定义](../../DATASET.md)*
