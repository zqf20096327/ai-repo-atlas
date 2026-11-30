# salespeak-ai/buyer-eval-skill

⭐ 71 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/salespeak-ai/buyer-eval-skill) · 组织维护

**给 B2B 软件采购者做供应商调研与循证评分的 Claude Code 技能**

以 Claude Code/Claude 桌面端技能形式运行的采购分析工具：输入候选供应商后，它调研供应商声明、与供应商发布的 AI agent 对话以获取具体回答，按供应商文档/独立证据/自有材料四级证据体系给每条声明标注 Verified/Qualified/Contradicted 等状态，输出按决策影响排序的待问问题、1-5 权重评分（Deep Eval 模式）以及单文件 HTML 的 Decision Brief。安装方式为 git clone 到 Claude 技能目录，报告写入 ~/buyer-eval-reports/。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四级证据体系：每条供应商声明标注证据来源与验证状态
- Quick Eval 与 Deep Eval（含权重评分、专家问题清单）两种模式
- 可将供应商 AI agent 作为第一方信源进行追问对话
- 输出无依赖的单文件 HTML Decision Brief，支持保存可复用采购上下文

## 适用场景

- 采购前核验供应商营销声明与独立证据是否一致
- 生成给安全负责人/财务/决策层的尽职调查简报
- 整理演示时要问供应商的针对性问题清单
- 企业 IT 统一管控遥测开关并部署配置

## 场景标签

 · 领域:企业采购/软件选型工具

## 证据(README 行号)

> L6: **An AI analyst for buying B2B software.**
> L85: git clone https://github.com/salespeak-ai/buyer-eval-skill.git ~/.claude/skills/buyer-eval-skill
> L92: In Claude Code or the Claude desktop app, ask in plain language:

## 星数曲线

```mermaid
xychart-beta
    title "salespeak-ai/buyer-eval-skill 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-30"]
    y-axis "stars" 66 --> 72
    line [67, 68, 69, 67, 70, 71, 71]
```

2026-10-28 67 → 2026-11-30 71（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `162653c1391a` · [字段定义](../../DATASET.md)*
