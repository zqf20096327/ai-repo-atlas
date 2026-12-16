# scanaislop/aislop

⭐ 823 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/scanaislop/aislop) · [官网](https://scanaislop.com) · 组织维护

**检测 AI 编码代理遗留代码坏味道的本地代码质量扫描 CLI**

面向 AI 辅助开发的代码质量扫描器：内置 50+ 条确定性规则，覆盖 12 种语言目标（TypeScript/JavaScript/Python/Go/Rust/Java/C/C++ 等），检测叙事性注释、吞掉的异常、隐藏回退、as any 断言、幻觉导入、重复辅助函数、死代码等模式，并对每次变更打 0–100 分。运行路径不含 LLM，同一输入产出相同分数；提供 scan/fix/agent/ci 子命令、编辑钩子、行内抑制与 SARIF 之外的 JSON 报告。经 npm、Homebrew、PyPI 分发，需要 Node.js ≥20。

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

- 50+ 条确定性规则覆盖 12 种语言，运行时无 LLM 调用
- 对变更打 0–100 分并提供 README 公开徽章
- aislop agent 可调度本地已装的编码代理（Codex/Claude Code/OpenCode）在 git worktree 中修复
- 支持 CI 模式（JSON+门禁）、行内抑制与 .aislopignore 忽略

## 适用场景

- 在 CI 中为 AI 辅助产出的代码设置分数门禁
- 安装编辑钩子让编码代理在每次提交前清理自身坏味道
- 统一扫描多语言仓库中的死代码与重复实现

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L7: The patterns Claude Code, Cursor, Codex, and OpenCode leave behind: narrative comments above self-explanatory code, 
> L9: aislop catches them. 50+ rules across 12 language targets (TypeScript, JavaScript, Expo / React Native, Python, Go, 

## 星数曲线

```mermaid
xychart-beta
    title "scanaislop/aislop 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 739 --> 830
    line [746, 748, 752, 755, 766, 769, 772, 775, 779, 784, 789, 798, 802, 803, 806, 809, 813, 815, 816, 819, 820, 823]
```

2026-11-17 746 → 2026-12-16 823（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `03fdbcfa2483` · [字段定义](../../DATASET.md)*
