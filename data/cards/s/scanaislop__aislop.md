# scanaislop/aislop

⭐ 840 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/scanaislop/aislop) · [官网](https://scanaislop.com) · 组织维护

**检测 AI 生成代码残留问题的本地代码质量扫描 CLI**

面向 AI 辅助开发的代码质量扫描器：针对 Claude Code、Cursor 等 coding agent 留下的叙事注释、吞没异常、隐藏 fallback、as any 断言、幻觉 import、重复助手函数、死代码、todo 存根等模式，提供 50+ 条确定性规则，覆盖 12 种语言，对每次变更打 0–100 分。运行路径无 LLM，同输入同输出。支持本地扫描、CI 门禁、自动修复、编辑钩子，以及调用用户已装的 coding agent 做修复会话；通过 npm/Homebrew/PyPI 分发，Node ≥ 20。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 确定性规则覆盖 12 种语言，运行时无 LLM，输出可复现
- scan/fix/agent/ci/hook 子命令：本地扫描、自动修复、CI JSON 门禁与逐编辑钩子
- aislop agent 在 git worktree 中调用 Codex/Claude Code/OpenCode 修复并复扫验证
- 0–100 评分、规则级 severity 覆盖、行内抑制指令与 .aislopignore 路径忽略

## 适用场景

- 在提交前扫描项目，清理 AI coding agent 留下的死代码和吞没异常
- 在 CI 中以分数门禁拦截含 AI slop 的变更
- 用逐编辑钩子让 coding agent 在修改落地前自动修复问题

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L9: aislop catches them. 50+ rules across 12 language targets (TypeScript, JavaScript, Expo / React Native, Python, Go, 
> L47: aislop agent                 # repair with your coding agent (Codex/Claude/OpenCode)
> L218: `aislop agent` keeps the deterministic scanner in charge while using the coding agent you already have installed. 

## 星数曲线

```mermaid
xychart-beta
    title "scanaislop/aislop 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 766 --> 842
    line [772, 775, 779, 784, 789, 798, 802, 803, 806, 809, 813, 815, 816, 819, 820, 823, 822, 827, 829, 832, 834, 836, 836]
```

2026-11-25 772 → 2026-12-24 836（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `02d69bdd2e56` · [字段定义](../../DATASET.md)*
