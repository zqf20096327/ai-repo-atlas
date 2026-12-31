# scanaislop/aislop

⭐ 844 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/scanaislop/aislop) · [官网](https://scanaislop.com) · 组织维护

**AI 辅助开发的代码质量扫描器：本地/CI 检出 AI slop 代码**

面向 AI 编码助手产出的代码缺陷的确定性扫描器：以 50+ 条规则覆盖 12 种语言目标，检测叙述性注释、被吞异常、隐藏回退、`as any` 断言、幻觉导入、重复辅助函数、死代码、todo 桩与超大函数等，并对每次变更打 0–100 分。运行路径无 LLM，相同输入得到相同分数，可在本地或 CI 中运行，支持 `fix` 自动修复机械性问题，并通过 `aislop agent` 调用用户已安装的编码代理做修复会话。MIT 许可的免费 CLI，需 Node ≥ 20（pipx 途径也需 Node.js）。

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

- 50+ 规则覆盖 12 种语言目标，每次变更打 0–100 分
- 运行路径无 LLM，确定性输出，亚秒级扫描
- 发布到 npm/Homebrew/PyPI 多渠道，支持 CI 模式（JSON + gate）
- aislop agent 在 git worktree 中调用已安装编码代理并验证结果

## 适用场景

- 在 CI 中对 AI 生成的代码设质量门禁
- 安装 hook 让编码代理在每次编辑后修复 slop
- 扫描存量项目检出死代码、重复辅助函数与被吞异常
- 在 README 上展示项目质量分徽章

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L9: aislop catches them. 50+ rules across 12 language targets (TypeScript, JavaScript, Expo / React Native, Python, Go, 
> L218: `aislop agent` keeps the deterministic scanner in charge while using the coding agent you already have installed. 

## 星数曲线

```mermaid
xychart-beta
    title "scanaislop/aislop 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 794 --> 849
    line [798, 802, 803, 806, 809, 813, 815, 816, 819, 820, 823, 822, 827, 829, 832, 834, 836, 840, 842, 844, 845, 844]
```

2026-12-02 798 → 2026-12-31 844（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `38a612f5321a` · [字段定义](../../DATASET.md)*
