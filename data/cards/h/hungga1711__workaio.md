# hungga1711/workaio

⭐ 7 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hungga1711/workaio) · [官网](https://workaio.hungga1711.dev/live-demo) · 个人维护 · 中文 README

**自托管的一体化任务/聊天/文档/项目管理应用，AI 功能可选**

面向企业内部协作的自托管应用：单一部署覆盖任务看板（列表、时间线、子任务、依赖、循环任务）、频道聊天与会议纪要、请假/采购等审批流、协作文档与白板。AI 为可选模块：可接入 API key、OpenAI 兼容服务器或本地模型，用于问答、创建更新任务、总结频道、生成 Office 文件，且每次修改需用户确认；另有默认关闭的 AI Insights 记录员工使用 AI 的情况。所有功能在无 AI 时可用，数据不出自托管服务器，支持英/越/中/西四种语言。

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

- 任务、聊天、审批、文档白板一体化自托管部署
- 可选 AI：接入 API key、OpenAI 兼容服务器或本地计算机上的模型
- AI 修改任务需逐条确认；AI Insights 默认关闭并记录敏感数据拦截
- 提供 Docker 安装脚本、备份/恢复/升级脚本与 DISABLED_FEATURES 裁剪

## 适用场景

- 在自家服务器上替代多套工具统一管理任务与沟通
- 接入公司自有模型让 AI 创建/更新任务并总结频道
- 开启 AI Insights 了解团队使用 AI 的用途与敏感数据风险

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L25: - **The company's own AI (optional):** connect an API key, any OpenAI-compatible server or a model on your own
> L33: **Progress** shows each person and department. Nothing is sent to us or to any third party; every feature works
> L123: - **AI is optional.** Without a connected AI, the AI screens are hidden and everything else works. AI keys are sto

## 星数曲线

```mermaid
xychart-beta
    title "hungga1711/workaio 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-18 7 → 2026-12-25 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `06a4aaff0e2c` · [字段定义](../../DATASET.md)*
