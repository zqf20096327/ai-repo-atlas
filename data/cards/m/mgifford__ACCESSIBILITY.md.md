# mgifford/ACCESSIBILITY.md

⭐ 91 · CSS · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mgifford/ACCESSIBILITY.md) · [官网](https://mgifford.github.io/ACCESSIBILITY.md) · 个人维护

**指导编码 AI 生成无障碍代码的开放格式规范与模板集**

提供 ACCESSIBILITY.md 这一人类与机器可读的清单格式（与 AGENTS.md 对齐），用于声明项目的无障碍承诺：包含 WCAG 2.2 AA 基线与 AAA 追加目标、已知障碍披露、issue 标签分类、CI/CD 强制检查等三个支柱。仓库提供可复制模板、AGENTS.md 代理指令、axe-core/Lighthouse 工作流示例、pre-commit 配置与可信来源注册表。面向项目维护者与贡献者；README 自述仍处于实验阶段，内容多由 AI 生成且未经充分实地验证。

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

- 提供可复制的 ACCESSIBILITY-template.md 与 AGENTS.md 代理指令
- CI/CD 工作流示例在每次 PR 运行 axe-core 测试并在关键问题时使构建失败
- GitHub Copilot coding agent 引导流程自动填写模板并开草稿 PR
- 机器可读的可信来源注册表 TRUSTED_SOURCES.yaml

## 适用场景

- 为我的开源项目添加无障碍承诺声明与贡献者守则
- 在 CI 中加入 axe-core 无障碍检查防止回归
- 让 Copilot/Cursor 等编码助手遵循 WCAG 规范生成代码

## 场景标签

 · 领域:软件工程/无障碍标准

## 证据(README 行号)

> L5: Just as `SECURITY.md` defines how to handle vulnerabilities, **`ACCESSIBILITY.md`** defines the inclusive state of a
> L93: 3. **For AI Agents:** It provides explicit "System Instructions" for LLMs (like Copilot, Cursor, or GPT-4) to ensur
> L134: This repository provides templates and guidance to help you implement `ACCESSIBILITY.md` in your own projects.

## 星数曲线

```mermaid
xychart-beta
    title "mgifford/ACCESSIBILITY.md 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2027-01-02"]
    y-axis "stars" 85 --> 92
    line [86, 87, 88, 89, 90, 91, 91]
```

2026-12-04 86 → 2027-01-02 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d823cddaceea` · [字段定义](../../DATASET.md)*
