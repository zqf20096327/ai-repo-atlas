# Intai/story-flow

⭐ 16 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Intai/story-flow) · 组织维护

**基于 Claude Code 的敏捷故事开发工作流插件**

一套运行于 Claude Code 的插件工作流，覆盖从故事草稿到已测实现的过程：用 /draft-story、/review-story 生成并评审技术故事 markdown，/analyze-tasks 分析任务并行性，通过设计 PR 做前置评审，/implement-story 以隔离子代理循环执行任务，/execute-scenario 在浏览器中直接执行 BDD 场景并可录制为 Playwright 脚本用于回归。支持 /deliver-story 全流程自主运行（跳过设计 PR、以草稿形式开启被阻塞的 PR、不合并）。依赖团队已就绪的故事与已认证的工具链（MCP 服务器与各类 CLI）。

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

- 故事 markdown 先行：设计评审前不写代码，减少返工
- 子代理隔离上下文实现任务，独立任务并行执行
- 浏览器直接执行 BDD 场景并可录制 Playwright 回归脚本
- /triage-failed-scenarios 可接入回归流水线自动维护测试

## 适用场景

- 让 Claude Code 按 BDD 流程交付 Jira/ClickUp 故事
- 为回归流水线自动分诊失败的 Playwright 场景
- 为无场景的历史代码补建 BDD 场景

## 场景标签

`浏览器自动化` `工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: This workflow leverages Claude Code to automate and streamline software development, from story planning to fully te
> L172: Add this marketplace to Claude Code:

## 星数曲线

```mermaid
xychart-beta
    title "Intai/story-flow 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `10949014f6cc` · [字段定义](../../DATASET.md)*
