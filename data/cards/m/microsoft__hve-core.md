# microsoft/hve-core

⭐ 1,694 · PowerShell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/hve-core) · 组织维护

**给 GitHub Copilot 项目用的 agentic SDLC 框架组件集**

Microsoft 维护的 agentic 软件开发生命周期（SDLC）框架，以插件形式分发领域技能、斜杠命令、专家子代理和工作流指令，将约 80 项标准、安全/合规流程、架构评审等组织实践编码进工作流。核心理念是 "AI carries the rules, humans keep the judgment"。通过 VS Code Customizations、Copilot CLI 插件市场或 VS Code 扩展安装，提供 /rpi、/code-review、/hve-setup 等命令。README 明确标注其处于快速演化阶段，不向后兼容，建议作为模式来源而非生产依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 /rpi、/code-review、/hve-setup 等斜杠命令与 RPI 工作流画布
- Guard 隔离的只读子代理覆盖安全、隐私、负责任 AI、供应链等工作流
- 8 个自动应用于匹配文件的工作流/文档/治理指令
- 按 hve-base/delivery/planning/trust-and-safety 拆分核心插件可单独安装

## 适用场景

- 为团队落地统一的安全、合规与架构评审流程
- 用 /rpi 命令跑完整的 Research-Plan-Implement-Review 会话
- 对本地改动或 PR 运行 /code-review 自动审查
- Fork 后改造为团队自有的 agentic SDLC

## 场景标签

`代码审查` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L26: HVE Core is a highly opinionated agentic software development lifecycle (SDLC) framework. Its core value lies in co
> L34: * Consolidated domain skills that add reusable workflows, slash commands, and tool capabilities (`/rpi`, `/code-rev
> L47: 1. Choose All (`hve-core`) or core focused plugins. All (`hve-core`) includes the four core plugins (`hve-base`, `h

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/hve-core 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1616 --> 1701
    line [1623, 1625, 1626, 1629, 1643, 1644, 1646, 1648, 1650, 1652, 1655, 1660, 1661, 1663, 1668, 1675, 1677, 1679, 1682, 1686, 1694]
```

2026-11-19 1,623 → 2026-12-18 1,694（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `96c625e4cccb` · [字段定义](../../DATASET.md)*
