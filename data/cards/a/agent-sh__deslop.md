# agent-sh/deslop

⭐ 10 · JavaScript · 推送 2026-12-02 · [GitHub](https://github.com/agent-sh/deslop) · 个人维护

**Agent 代码变更的残留物清理工具：检测并确认修复**

面向 agent 写代码场景的一站式清理检查：基于 git diff 检测变更遗留的过期引用、失同步文档、重复代码、过长函数、agent 配置错误等十余类问题，软件产出候选发现后可选调用小型模型逐条确认，确认的修复按请求应用。检测器在变更干净时零 token 消耗，模型只读取被标记的行及其上下文；无模型配置时仍输出发现清单。需 Git 与 Node.js，ripgrep 可加速大仓库扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 git 的检测器：变更干净时不消耗 token
- small model 逐条确认发现，仅读取被标记行及前后两行
- 覆盖 20+ 检查项：stale-mention、版本不一致、changelog 缺失、复杂度等
- 支持 codex/claude/opencode/agy/pi 多种 harness 作为确认模型入口

## 适用场景

- 合并前清理 agent 生成的 PR 中的过期引用与残留
- 检查变更后文档、changelog 与代码是否同步
- 扫描 PR 描述与实际改动不符的情况
- 用小型模型低成本确认检测发现后再应用修复

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: One cleanup pass over a change: leftovers of what it removed or renamed, docs that no longer match the code, duplica

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/deslop 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-17 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `8d3dc9cd75b1` · [字段定义](../../DATASET.md)*
