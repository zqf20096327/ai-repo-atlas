# NotXf1le/choosekit

⭐ 24 · JavaScript · Apache-2.0 · 推送 2026-11-06 · [GitHub](https://github.com/NotXf1le/choosekit) · 个人维护

**TypeScript 库：从文本/图像打分有限选项并返回类型化概率决策**

choosekit 是一个 TypeScript 库（另带 MCP server），对调用者提供的有限选项集合，利用模型在各候选分支上的条件 token log 概率打分，返回选中的 key 与归一化概率分布。支持文本与图像输入（PNG/JPEG/WebP），提供 llama.cpp、Ollama、OpenRouter 三种后端及自定义 Scorer 接口；面向需要在已知选项中让 agent 做路由、审批、分类等决策的开发者。返回概率仅做归一化，非校准的正确性估计；要求 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 token 条件 log 概率对有限选项打分并归一化为概率分布
- llama.cpp/Ollama/OpenRouter 三后端，支持图像输入与 chooseMany 并发多问题
- 提供 choosekit-mcp 只读 MCP server（choose/chooseMany 工具）
- 无遥测、无运行时依赖，支持自定义 Scorer 接口

## 适用场景

- agent 在审批/拒绝、消息路由、工具选择等已知选项间做决策
- 对截图判定界面状态并输出概率分布
- 通过 MCP server 让 Claude Code 等调用选择工具

## 场景标签

 · 领域:LLM 基础设施/推理工具

## 证据(README 行号)

> L3: `choosekit` scores a finite set of choices and returns a typed decision with a probability distribution.
> L47: `choosekit` scores choices using the model's conditional log probabilities at the token branches that distinguish t

## 星数曲线

```mermaid
xychart-beta
    title "NotXf1le/choosekit 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-21 24 → 2026-12-20 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a013d1df7254` · [字段定义](../../DATASET.md)*
