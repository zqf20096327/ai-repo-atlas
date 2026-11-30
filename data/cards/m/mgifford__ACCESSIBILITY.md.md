# mgifford/ACCESSIBILITY.md

⭐ 86 · CSS · MIT · 推送 2026-11-15 · [GitHub](https://github.com/mgifford/ACCESSIBILITY.md) · [官网](https://mgifford.github.io/ACCESSIBILITY.md) · 个人维护

**为项目提供可被 AI 编码代理读取的无障碍声明模板与治理框架**

一个开放格式的仓库，定义 ACCESSIBILITY.md 文件标准（与 AGENTS.md 对齐）：包含 WCAG 符合度披露、问题分类标签、PR 合入门禁、严重度矩阵等治理条目，以及接入 axe-core/Lighthouse 的 CI 工作流和 pre-commit 示例。提供模板文件、GitHub Actions 样例、组件级最佳实践文档与可信来源 YAML 注册表，供维护者复制到自己的仓库。README 明确声明项目处于实验阶段，内容多由 AI 生成且未经充分验证。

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

- 提供 ACCESSIBILITY-template.md 模板与 AGENTS.md 代理指令，可直接复制采用
- CI/CD 示例工作流在每次 PR 运行 axe-core 测试并对关键问题使构建失败
- Copilot 编码代理 bootstrap 工作流：分析仓库生成草稿 PR（需 Copilot 订阅）
- TRUSTED_SOURCES.yaml 提供带授权/许可/AI 使用字段的机器可读来源注册表

## 适用场景

- 为开源项目建立无障碍承诺声明与 a11y 问题治理流程
- 让 Copilot/Cursor 等 AI 编码助手遵循 WCAG 2.2 AA 规范生成代码
- 在 PR 流程中加入 axe-core 自动化无障碍检查门禁

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Just as `SECURITY.md` defines how to handle vulnerabilities, **`ACCESSIBILITY.md`** defines the inclusive state of a
> L77: 3. **For AI Agents:** It provides explicit "System Instructions" for LLMs (like Copilot, Cursor, or GPT-4) to ensur
> L117: This repository provides templates and guidance to help you implement `ACCESSIBILITY.md` in your own projects.

## 星数曲线

```mermaid
xychart-beta
    title "mgifford/ACCESSIBILITY.md 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-29", "2026-11-30"]
    y-axis "stars" 78 --> 87
    line [79, 80, 82, 83, 84, 86, 86]
```

2026-10-28 79 → 2026-11-30 86（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e2e27a10386a` · [字段定义](../../DATASET.md)*
