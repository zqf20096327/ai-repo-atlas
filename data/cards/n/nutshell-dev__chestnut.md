# nutshell-dev/chestnut

⭐ 11 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nutshell-dev/chestnut) · 组织维护

**给个人用户的单一 AI 助手：按意图派发工作并验证完成**

以 TypeScript 编写的 CLI 型 AI 助手工具：主助手（Motion）保持对话承载用户意图，将实际工作派发给独立的 claw 执行单元。每个 claw 拥有专属上下文窗口与 git 版本化工作区，按合同中定义的交付物与验证门槛（脚本或 LLM 判断）执行子任务，附带漂移纠偏与经验回写技能池机制。所有消息与合同以磁盘文件存储，可追溯执行轨迹。通过 git clone 源码安装，需 Node.js ≥ 22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 合同制派发：从完整对话生成含交付物与验证方式的合同
- 验证门槛：子任务须通过脚本或 LLM 检查才算完成
- 每个 claw 独立上下文窗口与自动提交的 git 工作区
- 完成的经验回写共享技能池，供同类任务复用

## 适用场景

- 用自然语言让助手代为执行项目搭建等多步骤工作
- 并行多个任务的同时保持主对话随时可用
- 离线本地运行：接 Ollama 无 API key、数据不出本机

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: *A single AI agent — small enough to keep its full attention on what you want.*
> L16: The whole of chestnut is built to protect your intent — from your words to what actually gets done. Your assistant 
> L46: **Local-first, provider-agnostic.** Connect Ollama and run with no API key, no network, no data leaving your machin

## 星数曲线

```mermaid
xychart-beta
    title "nutshell-dev/chestnut 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-26 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a1b8f6d3ead8` · [字段定义](../../DATASET.md)*
