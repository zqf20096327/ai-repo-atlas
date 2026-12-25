# luwrain/core

⭐ 24 · Java · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/luwrain/core) · [官网](https://luwrain.org) · 组织维护

**为视障用户无障碍平台的 Java 核心：让应用对盲人与 LLM 同样可操作**

LUWRAIN 无障碍平台的核心仓库，提供面向盲人的跨平台环境基础：区域(area)模型、事件与热点的语音/盲文输出机制、严格 UI 线程模型和 Luwrain 门面。其 AI harness 通过 LangChain4j 连接语言模型，AreaAiOperations 接口将具体应用（如编辑器）的操作暴露为模型工具；模型请求在后台线程执行，工具经 runUiSafely 在 UI 线程落盘，错误以异常消息返回模型。面向使用 Java 构建可访问应用的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 区域模型同时服务语音/盲文输出与 AI 观察操作环境
- AreaAiOperations 接口将应用操作暴露为 LLM 工具，聊天层通用复用
- 模型调用在后台线程、工具执行在 UI 线程的线程安全架构
- 基于 LangChain4j 连接语言模型

## 适用场景

- 构建从设计上就可通过语音/盲文访问的 Java 应用
- 让 LLM 在编辑器等应用内代用户读选区、改写并插回文本
- 为应用增加不改变聊天层的可扩展工具集

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: This repository contains the shared core, including the area model and the harness infrastructure that turns accessi
> L27: - the chat and tool interfaces that form the AI harness.
> L34: 2. The chat, implemented by ```AreaAiChat```, keeps the dialog history and connects a language model through LangCh

## 星数曲线

```mermaid
xychart-beta
    title "luwrain/core 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-24 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1339969dcd98` · [字段定义](../../DATASET.md)*
