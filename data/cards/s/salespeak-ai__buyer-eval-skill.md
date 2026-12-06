# salespeak-ai/buyer-eval-skill

⭐ 71 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/salespeak-ai/buyer-eval-skill) · 组织维护

**给采购者用的 Claude Code 技能：调查 B2B 供应商声明并评分**

以 Agent Skill 形式安装的 AI 分析工具：输入待评估的 B2B 软件供应商，它会调查供应商声称的能力，将证据分为供应商声明、供应商证据、独立证据与买方自有证据四类，输出带验证状态（Verified/Contradicted 等）的声明清单、按决策影响排序的待解答问题、演示提问与一份单文件 HTML Decision Brief。提供 Quick Eval（默认）与 Deep Eval（完整尽调、1-5 加权评分）两种模式，可向供应商的 AI agent 发起追问，支持保存买方上下文以便复用。安装方式为 git clone 或 release zip 放入 skills 目录；web 端不支持 agent 对话与 HTML 报告。遥测默认关闭、需一次性征得同意，IT 管理员可环境变量或配置文件锁定禁用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明—证据映射：每条供应商声明标注来源与五级验证状态
- Quick/Deep 两种评估模式，Deep 含 1-5 加权评分
- 可与供应商发布的 AI agent 对话并追问，答案按供应商声明处理
- 输出单文件 HTML Decision Brief，可保存买方上下文至本地 JSON

## 适用场景

- 采购前调查多个候选供应商的宣称能力是否属实
- 为采购委员会准备一份可转发的决策简报
- 生成向供应商演示环节要问的问题清单

## 场景标签

 · 领域:企业采购/软件选型

## 证据(README 行号)

> L7: **An AI analyst for buying B2B software.**
> L85: Buyer Eval is an Agent Skill: a folder with `SKILL.md` at its root. Install it where your client loads skills. For 
> L41: - **Claims vs. evidence.** Every material vendor claim, where it came from, a

## 星数曲线

```mermaid
xychart-beta
    title "salespeak-ai/buyer-eval-skill 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-25", "2026-12-06"]
    y-axis "stars" 66 --> 72
    line [67, 70, 71, 71]
```

2026-11-06 67 → 2026-12-06 71（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `612b0adb2807` · [字段定义](../../DATASET.md)*
