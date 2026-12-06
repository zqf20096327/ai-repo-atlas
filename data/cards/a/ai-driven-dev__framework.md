# ai-driven-dev/framework

⭐ 600 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ai-driven-dev/framework) · [官网](https://www.ai-driven-development.org) · 组织维护 · 中文 README

**为 AI 编码工具提供标准化 SDLC 工作流的插件框架**

一个面向软件开发全流程（SDLC）的插件市场框架，通过 9 个插件、58 个技能、4 个 agent 组织标准化工作流与共享实践，覆盖项目记忆/上下文生成、计划-构建-审查-测试-调试、提交与 PR、产品文档、头脑风暴与事实核查、特性编排（issue 到 PR）等环节；以 marketplace 插件或平铺文件两种形式分发，兼容 Claude Code、Cursor、GitHub Copilot 等多种 AI 编码工具，通过 npx CLI 安装，要求 Node 22.12+。面向使用 AI 编码工具的工程团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个插件、58 个技能、4 个 agent，按 SDLC 环节组织
- 支持 marketplace 插件与平铺文件两种分发形式
- 覆盖项目记忆、上下文生成、issue-to-PR 自动化等流程
- 提供 token 用量遥测插件（opt-in）

## 适用场景

- 让 AI 编码工具按团队标准化工作流交付一个完整特性
- 为项目建立可复用的 AI 项目记忆与上下文
- 统一团队在 commit、PR、release 等 VCS 流程中的 AI 使用方式
- 按目标（修 bug、建功能）查找并运行对应技能

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: ## Enterprise-grade SDLC for high-quality production software development.
> L34:  Claude Code ✅ ✅ ✅
> L51: npx @ai-driven-dev/cli@latest setup

## 星数曲线

```mermaid
xychart-beta
    title "ai-driven-dev/framework 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 527 --> 606
    line [533, 552, 554, 555, 557, 558, 559, 562, 564, 567, 571, 572, 575, 579, 580, 586, 588, 589, 593, 595, 597, 600, 600]
```

2026-11-06 533 → 2026-12-06 600（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `fd71cfd0cbfd` · [字段定义](../../DATASET.md)*
