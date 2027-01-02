# scanaislop/aislop

⭐ 848 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/scanaislop/aislop) · [官网](https://scanaislop.com) · 个人维护

**扫描 AI 编码遗留坏代码的本地/CI 检查器**

面向使用 AI 编码代理（Claude Code、Cursor、Codex、OpenCode）的开发者的代码质量扫描 CLI：以 50+ 条确定性规则扫描 12 种语言目标，检测叙事注释、吞没异常、隐藏回退、as any 转换、幻觉导入、重复辅助函数、死代码、todo 存根与超长函数，为每次变更打 0–100 分。运行路径不含 LLM，输出确定可复现；支持 aislop fix 自动修复机械性问题、aislop agent 调用本地编码代理修复、CI 模式与 README 徽章。发布于 npm、Homebrew、PyPI 等渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 确定性规则覆盖 12 种语言，运行时无 LLM
- 0–100 评分、JSON 报告、CI 门禁与公共徽章
- aislop agent 在 git worktree 中调用本地编码代理修复并复核
- 支持 per-rule severity、行内抑制与 .aislopignore 路径忽略

## 适用场景

- 在 CI 中对 AI 辅助开发的变更做质量门禁
- 让编码代理在每次编辑后自动清理 slop 代码
- 统一检查多语言仓库的重复/死代码与安全问题

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: aislop catches them. 50+ rules across 12 language targets (TypeScript, JavaScript, Expo / React Native, Python, Go, 
> L44: Coverage includes formatting, linting, complexity, AI-slop detection, and security checks. Some checks use optional
> L218: `aislop agent` keeps the deterministic scanner in charge while using the coding agent you already have installed. 

## 星数曲线

```mermaid
xychart-beta
    title "scanaislop/aislop 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 799 --> 852
    line [803, 806, 809, 813, 815, 816, 819, 820, 823, 822, 827, 829, 832, 834, 836, 840, 842, 844, 845, 844, 848, 848]
```

2026-12-04 803 → 2027-01-02 848（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `965e66ac8488` · [字段定义](../../DATASET.md)*
