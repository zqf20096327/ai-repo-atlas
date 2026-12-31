# aradlein/hass-agent-llm

⭐ 49 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/aradlein/hass-agent-llm) · 个人维护

**用任意 OpenAI 兼容 LLM 控制和查询 Home Assistant 智能家居**

一个 Home Assistant 自定义集成组件，扩展其原生 conversation 平台：接入任意 OpenAI 兼容端点（云端或本地），自动注入实体状态上下文，提供 ha_control/ha_query 内置工具与自定义 REST/服务工具，支持 ChromaDB 向量实体检索、自动记忆提取与召回、多轮语音会话持久化和流式输出。通过 HACS 或手动复制安装，要求 HA 2026.3.1+；ChromaDB、嵌入模型、Wyoming TTS 为可选依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI/Azure OpenAI/Ollama/LocalAI/LM Studio 及任意 OpenAI 兼容端点
- ChromaDB 向量库实现实体语义搜索与上下文注入
- 自动提取与召回长期记忆（按会话语言）
- 按设备独立的语音多轮会话持久化与流式响应

## 适用场景

- 用自然语言控制家里的灯光、门锁、温控等设备
- 为 Home Assistant 语音助手接入本地或云端大模型
- 让智能助手记住家庭成员的偏好并跨对话召回
- 通过自定义工具把自有 REST API 暴露给语音/对话流程

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L33: Home Agent extends Home Assistant's native conversation platform to enable natural language control and monitoring 
> L36: - Natural language home control through any OpenAI-compatible LLM
> L47: - **LLM Integration** - Works with OpenAI, Azure OpenAI, Ollama, LocalAI, LM Studio, or any OpenAI-compatible endpo

## 星数曲线

```mermaid
xychart-beta
    title "aradlein/hass-agent-llm 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 48 --> 51
    line [49, 50, 49, 50, 49, 49]
```

2026-12-02 49 → 2026-12-31 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6e113f88faa9` · [字段定义](../../DATASET.md)*
