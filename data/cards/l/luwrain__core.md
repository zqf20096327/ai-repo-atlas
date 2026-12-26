# luwrain/core

⭐ 24 · Java · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/luwrain/core) · [官网](https://luwrain.org) · 组织维护 · 中文 README

**盲人无障碍平台内核：将应用操作暴露为 LLM 工具**

LUWRAIN 无障碍平台的 Java 内核仓库，包含 area 模型、事件、热点、UI 线程规则与 ```Luwrain``` 门面。核心机制是以 area 为基础的统一基础设施：同一套描述机制对盲人提供语音/盲文输出，对 LLM 提供观察与操作环境的通道。通过 AreaAiChat 经 LangChain4j 连接语言模型，各应用实现 AreaAiOperations 接口即可将编辑器等操作暴露为模型工具；模型请求在后台线程执行，工具执行器在 UI 线程运行。本仓库仅为内核，不含完整平台。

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

- area/事件/热点模型同时服务盲文语音输出与 AI 可控性
- AreaAiOperations 接口使应用操作成为模型工具，聊天层通用不变
- 模型调用后台线程化、工具执行器经 runUiSafely 在 UI 线程运行
- 工具结果遵循与人类用户相同的 area 保证与限制

## 适用场景

- 为 LUWRAIN 平台开发天然无障碍的应用
- 让语言模型通过工具在编辑器等应用内执行实际操作
- 构建盲文/语音与 AI 共用的自描述应用环境

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: LUWRAIN Core is the kernel-level foundation of LUWRAIN, an accessibility-first, cross-platform environment for blind
> L28: - the chat and tool interfaces that form the AI harness.
> L35: 2. The chat, implemented by ```AreaAiChat```, keeps the dialog history and connects a language model through LangCh

## 星数曲线

```mermaid
xychart-beta
    title "luwrain/core 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-24 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `01fb457312f3` · [字段定义](../../DATASET.md)*
