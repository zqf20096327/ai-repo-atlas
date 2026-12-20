# a-lottes/aSPARK

⭐ 26 · MIT · 推送 2026-11-18 · [GitHub](https://github.com/a-lottes/aSPARK) · [官网](https://aspark.lottes.dev) · 个人维护

**给 Claude Code 用户的门控式敏捷 AI 开发流程插件**

以 Claude Code 插件形式安装的 Markdown 工作流，不依赖服务、账号或运行时。它编排一组角色化 agent——PO、设计师、工程经理、开发者、Reviewer、QA、发布经理——把每个功能推进 Specify→Plan→Act→Review→Keep 五阶段，各阶段设质量门，QA 可在真实浏览器中验证验收标准，所有产物落在项目的 .spark/ 目录形成可审计轨迹。默认各角色运行在 sonnet 模型；门为 prompt 强制，代码级强制由可选的 aspark-guard 提供；浏览器 QA 需额外的浏览器集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五阶段 SPARK 循环，每个阶段设质量门，产物以稳定 ID 全链路可追溯
- QA Tester 通过 /demo-day 在真实浏览器点击验证每条 AC，含双视口截图审查
- 轻量路径：满足六项检查的小改动可跳过完整循环，用户自行选择
- anti-generosity 评审标准默认启用：只读/模拟的检查必须标记 not-verified-live

## 适用场景

- 在 Claude Code 中按门控流程从想法推进到发布功能
- 对每个 diff 强制代码评审与浏览器 QA 后才合入
- 把功能规格、计划、评审、QA 记录沉淀为仓库内可读轨迹
- 给 CLI/API/支付类项目按 lenses 开启对应阶段检查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: aSPARK — an agile AI product team for Claude Code
> L6: aSPARK is a Claude Code plugin. No service, no account, no runtime: it is Markdown that installs into your project a
> L56: Every feature travels through five phases — **S**pecify, **P**lan, **A**ct, **R**eview, **K**eep — and may only mov

## 星数曲线

```mermaid
xychart-beta
    title "a-lottes/aSPARK 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-20"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-21 25 → 2026-12-20 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b73f93712049` · [字段定义](../../DATASET.md)*
