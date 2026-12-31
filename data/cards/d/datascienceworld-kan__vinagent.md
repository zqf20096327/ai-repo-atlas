# datascienceworld-kan/vinagent

⭐ 82 · Jupyter Notebook · MIT · 推送 2026-12-20 · [GitHub](https://github.com/datascienceworld-kan/vinagent) · [官网](https://datascienceworld-kan.github.io/vinagent) · 个人维护

**构建智能 Agent 助手的 Python 库：工具注册、记忆与可观测性**

Vinagent 是用于构建 Agent 助手的 Python 库，提供三类工具注册方式（函数装饰器、Python 模块、MCP 服务器）以及同步/异步/流式调用接口。支持多 Agent 团队自主规划任务并聚合结果，可将对话历史转为知识图谱作为长期记忆，并提供输入/输出/工具三层护栏。示例场景包括金融分析（股票数据获取与可视化）与网络搜索；默认工具依赖 Together AI 与 Tavily 的 API key，另支持 OpenAI 及本地 Hugging Face 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 函数/模块/MCP 三类工具动态注册机制
- 多 Agent 团队自主规划与结果聚合
- 对话历史转知识图谱的 Agent 记忆
- WebSocket 语音管线（VAD、STT/TTS、打断）与越南语本地模型

## 适用场景

- 搭建接入自定义工具链的领域自动化 Agent
- 金融分析场景下查询并可视化股票数据
- 接入 MCP 服务器为 Agent 扩展外部工具
- 构建多 Agent 协作的任务流水线

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L13: `vinagent` is a lightweight and flexible library designed for building smart agent assistants across various indust
> L15: With its modular tool system, you can easily extend your agent's capabilities by integrating a wide range of tools.

## 星数曲线

```mermaid
xychart-beta
    title "datascienceworld-kan/vinagent 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-12", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 76 --> 83
    line [77, 78, 79, 80, 81, 82, 82]
```

2026-12-01 77 → 2026-12-31 82（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `062d44fcf3f3` · [字段定义](../../DATASET.md)*
