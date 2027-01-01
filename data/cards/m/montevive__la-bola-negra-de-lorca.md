# montevive/la-bola-negra-de-lorca

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/montevive/la-bola-negra-de-lorca) · [官网](https://lorca.montevive.ai) · 组织维护

**AI Agent 续写洛尔卡未竟剧本并制作成 AI 电影的实验档案**

西班牙公司 Montevive AI 的实验项目：让 AI Agent 扮演洛尔卡，在模拟的 1936 年夏天以逐日循环方式续写其未完成剧本《La bola negra》，共五次模拟运行（两种模型、不同随机种子），最终产出 4,344 词剧本并制成 25 分钟 AI 生成电影。仓库保存完成的剧本（PDF/EPUB）、Agent 代码与提示词、五次运行的记录、2,336 条图像/视频/声音提示词、114 个工具的记录及 58 条经验教训。剧本未被人工修改，程序通过规则校验每次工具调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 逐日循环续写：状态存盘、25 步上限、12 个独立听众角色可提异议
- 完整公开五次模拟运行的日志、成本（$5.07–$12.33）与工具调用统计（14 个工具）
- 程序强制校验规则：洛尔卡原稿不可更改、完成前需通过五项程序性检查
- 58 条经验教训与 2,336 条电影制作提示词留存

## 适用场景

- 研究如何用 Agent 模拟作家逐日写作过程
- 借鉴其剧本与电影的全 AI 生成流程和提示词
- 了解 Agent 写长文时规则设计与完成判定的实践

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L11: Federico García Lorca (1898–1936), one of Spain's most celebrated modern poets and playwrights, left a play unfinis
> L104: It is a loop around a language model. Each simulated day is a new conversation, and the model remembers nothing fr
> L140: **Models and cost.** The published run used Claude Opus 5.5, for the agent and for the listeners, and cost $7.52. 

## 星数曲线

```mermaid
xychart-beta
    title "montevive/la-bola-negra-de-lorca 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-26 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0f513a08610e` · [字段定义](../../DATASET.md)*
