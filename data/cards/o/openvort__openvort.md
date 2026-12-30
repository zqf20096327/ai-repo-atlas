# openvort/openvort

⭐ 396 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/openvort/openvort) · [官网](https://openvort.com) · 组织维护 · 中文 README

**企业在 IM 中创建与真人协作的 AI 员工**

微涡（weiwo.com）旗下的开源 AI 开发与团队协作平台，企业在企业微信、钉钉、飞书中接入 AI 员工，参与需求分析、代码开发、项目管理。核心机制包括基于 Claude tool use 的 agentic loop 与多模型 Failover、异步任务执行（SSE 解耦）、插件化架构（Channel/Plugin 可插拔、pip install 扩展）、四级 Skill 知识体系与统一扩展市场。部署依赖 Docker 与 Python 3.11+，AI 功能需在面板配置 LLM API Key。采用 AGPL-3.0 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Claude tool use 的 agentic loop，Agent 自主调用工具并支持多模型 Failover
- 插件化架构：Channel 与 Plugin 可插拔，pip install 即可扩展，内置 10 个插件
- 四级 Skill 体系（内置/公共/个人/市场）与统一 Skill+Plugin 扩展市场
- AI 员工可一键创建 Docker 工作电脑，在自己的环境中写代码、跑脚本

## 适用场景

- 让 AI 员工在企业微信/钉钉/飞书中参与需求分析与代码审查
- 通过定时任务自动执行日报、测试等重复性工作
- 用 VortFlow 管理敏捷流程并由 AI 补全缺陷详情
- 通过扩展市场安装社区发布的 Skill 与 Plugin

## 场景标签

`聊天机器人` `代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: OpenVort 是微涡（weiwo.com）旗下的开源 AI 开发/团队协作工具，企业可以根据自身业务需求，创建专属的 AI 员工，让他们与真人同事一起在企业微信、钉钉、飞书等平台中沟通协作，参与需求分析、代码开发、项目管理等工
> L26: - **AI 驱动** — 基于 Claude tool use 的 agentic loop，Agent 自主决策调用工具，支持多模型 Failover
> L33: - **插件化架构** — Plugin 是 OpenVort 的核心扩展单元，Channel（IM 通道）和 Plugin（Tool + Prompt）均可插拔，`pip install` 即可扩展

## 星数曲线

```mermaid
xychart-beta
    title "openvort/openvort 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-28", "2026-12-30"]
    y-axis "stars" 392 --> 400
    line [398, 399, 397, 398, 393, 395, 396, 396]
```

2026-12-01 398 → 2026-12-30 396（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a0aa35d37590` · [字段定义](../../DATASET.md)*
