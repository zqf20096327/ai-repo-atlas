# mgifford/ACCESSIBILITY.md

⭐ 91 · CSS · MIT · 推送 2026-12-09 · [GitHub](https://github.com/mgifford/ACCESSIBILITY.md) · [官网](https://mgifford.github.io/ACCESSIBILITY.md) · 个人维护

**指导 AI 编码代理产出可访问代码的开放规范模板**

定义一份人类与机器可读的 ACCESSIBILITY.md 文件格式（与 AGENTS.md 对齐），用于声明项目的无障碍承诺：WCAG 2.2 AA 基线与 AAA 追加目标、已知障碍披露、运营治理标签与严重性矩阵，以及基于 axe-core/Lighthouse 的 CI 自动化护栏。仓库提供模板、示例工作流、pre-commit 配置与可信来源注册表；README 明确标注项目为实验性，内容多由 AI 生成且未在真实环境充分验证。面向开源维护者与开发者。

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

- 提供可直接复制的 ACCESSIBILITY-template.md 模板与 CI 工作流示例
- 为 AI 编码代理提供系统指令（AGENTS.md），约束其生成不可访问的代码模式
- 含 axe-core/Lighthouse 的 PR 级自动化检查与 pre-commit 配置示例
- 提供 Copilot 编码代理一键引导生成草稿的工作流

## 适用场景

- 为开源项目添加标准化的无障碍承诺声明
- 让 Copilot/Cursor 等编码助手遵循 WCAG 规范生成代码
- 在 CI 中自动运行无障碍检查并在严重问题时阻断构建

## 场景标签

 · 领域:软件开发规范/无障碍

## 证据(README 行号)

> L3: > **The open standard for project accessibility transparency, governance, and AI-assisted inclusion.**
> L5: Just as `SECURITY.md` defines how to handle vulnerabilities, **`ACCESSIBILITY.md`** defines the inclusive state of a
> L85: 3. **For AI Agents:** It provides explicit "System Instructions" for LLMs (like Copilot, Cursor, or GPT-4) to ensur

## 星数曲线

```mermaid
xychart-beta
    title "mgifford/ACCESSIBILITY.md 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 83 --> 92
    line [84, 86, 87, 88, 89, 90, 91, 91]
```

2026-11-25 84 → 2026-12-24 91（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c193270d53f4` · [字段定义](../../DATASET.md)*
