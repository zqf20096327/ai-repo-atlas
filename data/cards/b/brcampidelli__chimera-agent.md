# brcampidelli/chimera-agent

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/brcampidelli/chimera-agent) · 个人维护

**自托管的多模型协作 AI agent：多模型回答并合成，可跨会话记忆**

基于 Python 3.11-3.13 的自托管 agent：对困难问题同时询问多个模型，由一个模型比较答案、再由合成器生成综合回复；支持跨会话存储用户告知的事实、把重复任务转为可复用技能，并可自主规划、使用工具、编辑文件、运行测试，仅保留通过的变更。风险动作先经安全检查，不可信代码可在可选的网络隔离容器中运行。通过 PyPI 安装，可运行于消息应用 bot、服务器部署与桌面应用；README 明确标注为 alpha，并声明学习机制尚未被证实提升任务效果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多模型询问+模型比较+合成器生成单一回答，按需触发以控制成本
- 自主完成目标：拆解、使用工具、编辑文件、运行测试并保留通过的变更
- 跨会话事实存储与可复用技能机制（可选）
- prompt injection 防御层默认开启，附带基准与 null result 公开发布

## 适用场景

- 自托管一个多模型协作的对话助手与任务执行 agent
- 把消息应用接入 24/7 运行的 AI bot
- 让 agent 自主修改代码并自行验证后提交变更

## 场景标签

`聊天机器人` `编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L23: For hard questions, Chimera asks **several** AI models at once; a model compares their answers,
> L28: Give it a goal and it plans, uses tools, checks its own work, and keeps only what actually works.
> L44: - 🚀 **It does the work, not just talk.** Give it a goal. It breaks it down, uses tools, edits files, runs the tests

## 星数曲线

```mermaid
xychart-beta
    title "brcampidelli/chimera-agent 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-27", "2026-12-11"]
    y-axis "stars" 28 --> 33
    line [29, 30, 32, 32]
```

2026-11-12 29 → 2026-12-11 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9af808ddb7de` · [字段定义](../../DATASET.md)*
