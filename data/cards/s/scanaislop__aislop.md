# scanaislop/aislop

⭐ 813 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/scanaislop/aislop) · [官网](https://scanaislop.com) · 组织维护

**扫描 AI 生成代码遗留问题的本地代码质量 CLI**

面向 AI 辅助开发流程的确定性代码扫描器：检测叙事性注释、被吞异常、隐藏回退、`as any`、幻觉导入、重复辅助函数、死代码等模式，覆盖 12 种语言 50+ 规则，为每次变更打 0-100 分。运行路径不调用 LLM，结果可复现，亚秒级完成。可本地运行或接入 CI，提供自动修复（fix）、调用已有编码代理的本地修复会话（agent）、hook、README 徽章与公开报告链接。Node ≥ 20，MIT 许可。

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

- 12 种语言、50+ 规则的确定性扫描，运行时不调用 LLM
- aislop fix 自动修复机械性问题，--safe 限制为不改变行为的修复
- aislop agent 在本地 git worktree 中调用已安装的编码代理并复核结果
- 支持 CI 门禁模式（JSON 输出）与公共分数徽章

## 适用场景

- 在 CI 中为合并设分数门槛，拦截 AI 代理留下的低质代码
- 每次编辑后通过 hook 让编码代理即时修复 slop
- 为已有仓库批量检测死代码与重复实现

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L9: aislop catches them. 50+ rules across 12 language targets (TypeScript, JavaScript, Expo / React Native, Python, Go, 
> L7: The patterns Claude Code, Cursor, Codex, and OpenCode leave behind: narrative comments above self-explanatory code, 
> L50: aislop ci                    # CI mode (JSON + gate)

## 星数曲线

```mermaid
xychart-beta
    title "scanaislop/aislop 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 689 --> 824
    line [700, 732, 737, 739, 742, 744, 745, 746, 748, 752, 755, 766, 769, 772, 775, 779, 784, 789, 798, 802, 803, 806, 809, 813]
```

2026-11-07 700 → 2026-12-07 813（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `22ffdeffe3e7` · [字段定义](../../DATASET.md)*
