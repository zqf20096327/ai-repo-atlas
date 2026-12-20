# MengPaul07/resume-studio

⭐ 10 · Python · MIT · 推送 2026-10-05 · [GitHub](https://github.com/MengPaul07/resume-studio) · [官网](job.chatverse.fun) · 个人维护

**AI 简历工作区：Agent 对话改简历、排版设计、模拟面试**

全栈（FastAPI + React）AI 简历工作区，覆盖导入、Agent 对话式改写、可视化排版、JD 对齐与模拟面试的完整流程。后端采用 function-calling agent loop，LLM 自主选择工具（最多每轮 6 次），工具调用与推理步骤经 SSE 流式输出到前端，带代码级 self-check 与回归评测脚本。简历、JD 与聊天历史默认存于浏览器本地；AI 功能需将简历/JD 内容发送至所配置的 LLM 服务商处理。TeX 以源码形式导出供用户自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- function-calling agent loop：LLM 自主选择工具执行字段级简历编辑
- 工具调用与推理过程经 SSE 实时流式输出，行为可观测、可回归评测
- 模板状态与简历内容分离，支持单栏/双栏布局与 HTML/TeX 导出
- 模拟面试流程含面试官推荐、简历/JD 依据提问、终止检测与复盘

## 适用场景

- 用自然语言让 Agent 重写和调整简历内容
- 针对目标 JD 找简历的对齐点并做定向改写
- 基于简历和 JD 进行多轮模拟面试练习
- 本地可视化设计简历排版并导出打印

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L40: Resume Studio is a full-stack AI workspace for the messy, iterative reality of job applications. Instead of treatin
> L69: * Function-calling agent loop
> L158: |Agent loop|LLM picks tools autonomously (`read_resume`, `add_entry`, `update_field`, `compose`, etc.) — up to 6 r

## 星数曲线

```mermaid
xychart-beta
    title "MengPaul07/resume-studio 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ff8954e5226a` · [字段定义](../../DATASET.md)*
