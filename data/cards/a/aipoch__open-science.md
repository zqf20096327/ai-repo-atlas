# aipoch/open-science

⭐ 4,383 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**本地优先的 AI 科研工作台：可复现研究与分享**

本地优先、模型后端可配置的桌面科研工作台，覆盖 macOS/Windows/Linux。用户创建研究项目，通过对话描述目标并附文件，由 agent 执行任务并支持 Python/R 执行、MCP 工具与技能扩展；结果带 Provenance 溯源，可导出 .science 研究包（含对话分支、文件版本与验证记录）供他人在只读记录中核查证据，或生成 Research Film 演示并导出 HTML/MP4。桌面版提供安装包，另有独立 CLI 与 Web UI，需自接模型 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .science 研究包导出/导入，收件人可回溯图表的输入与验证记录
- 通过 MCP 暴露 Core/Research/Literature 服务器，支持接入自有 agent
- Research Film 从已录制的会话生成演示，默认本地英文旁白
- 独立 CLI 归档自带 Node.js，无需另行安装 Node/npm

## 适用场景

- 将研究过程打包分享给同事，让其核查结果背后的证据
- 在本地桌面用 AI agent 执行带溯源的研究任务
- 把自己的 agent 通过 MCP 连接到本工具操作科研项目
- 为已完成的研究分支生成可演示的研究影片

## 场景标签

`科研工具` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L126: 1. Click **New project**, open a session, and describe your research goal, inputs, and expected outputs.
> L127: 2. Attach files, select a model and approval mode, then send the task. Use `@` to reference project files or `/` t

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3768 --> 5772
    line [5595, 5601, 5605, 5529, 5533, 5035, 5036, 5042, 4961, 4962, 4964, 4970, 4582, 4586, 4080, 4083, 4042, 4050, 4115, 4137, 4158, 3935, 3960, 4018, 4094, 4383]
```

2026-12-01 5,595 → 2026-12-31 4,383（-1,212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0130494eec49` · [字段定义](../../DATASET.md)*
