# mgifford/ACCESSIBILITY.md

⭐ 91 · CSS · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mgifford/ACCESSIBILITY.md) · [官网](https://mgifford.github.io/ACCESSIBILITY.md) · 个人维护

**开源无障碍规范模板：为项目与编码 Agent 提供可访问性指令**

以 ACCESSIBILITY.md 文件形式提供的开源格式标准，与 AGENTS.md 对齐，用于声明项目的无障碍（a11y）状态：包含 WCAG 2.2 AA 基线与 AAA 追加目标、已知障碍披露、issue 标签分类、PR 合并前的 a11y 检查要求，以及接入 axe-core/Lighthouse 的 CI 工作流示例。面向项目维护者与贡献者，提供模板复制、交互式提示生成器和 Copilot coding agent 引导工作流三种采用路径；同时为 LLM 编码助手提供系统指令以约束生成代码的无障碍性。README 声明项目处于实验阶段，内容部分由 AI 生成且未经充分验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 人机可读的 ACCESSIBILITY.md 清单格式，与 SECURITY.md 模式对齐
- 提供模板、CI 工作流、pre-commit 配置等可直接复制到项目的示例文件
- AGENTS.md 为 Copilot/Cursor 等编码 Agent 提供无障碍系统指令
- 支持 Copilot coding agent 自动分析仓库并生成草稿 PR 的引导工作流

## 适用场景

- 为开源项目添加无障碍承诺声明与治理流程
- 配置 CI 在每次 PR 上运行 axe-core 无障碍检查
- 让 AI 编码助手遵循 WCAG 2.2 AA 基线生成代码
- 用 Copilot agent 批量为多个仓库初始化 ACCESSIBILITY.md

## 场景标签

 · 领域:软件开发规范/无障碍工程

## 证据(README 行号)

> L5: Just as `SECURITY.md` defines how to handle vulnerabilities, **`ACCESSIBILITY.md`** defines the inclusive state of a
> L93: 3. **For AI Agents:** It provides explicit "System Instructions" for LLMs (like Copilot, Cursor, or GPT-4) to ensur
> L134: This repository provides templates and guidance to help you implement `ACCESSIBILITY.md` in your own projects.

## 星数曲线

```mermaid
xychart-beta
    title "mgifford/ACCESSIBILITY.md 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-31"]
    y-axis "stars" 85 --> 92
    line [86, 87, 88, 89, 90, 91, 91]
```

2026-12-02 86 → 2026-12-31 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ea3491dc1cef` · [字段定义](../../DATASET.md)*
