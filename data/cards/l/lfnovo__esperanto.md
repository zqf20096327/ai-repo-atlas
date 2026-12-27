# lfnovo/esperanto

⭐ 231 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lfnovo/esperanto) · 个人维护

**统一接口库：用同一套代码调用 15+ 家 LLM/嵌入/语音服务商**

Python 库，为 LLM、Embedding、Reranking、Speech-to-Text、Text-to-Speech 五类模型 API 提供统一调用接口，通过 AI Factory 创建模型实例并支持模型发现（结果缓存 1 小时）。所有服务商返回标准化响应对象，切换服务商无需改应用代码；直接以 httpx/websockets 调 API，不依赖厂商 SDK。支持同步/异步与流式输出，可转换为 LangChain chat 模型。transformers 本地模型与 MP3 输出需装对应 extra；pip 安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口覆盖 LLM/Embedding/Reranking/STT/TTS 五类能力
- 15+ 服务商标准化响应，切换不改动应用代码
- AI Factory 创建实例并缓存模型发现结果
- 支持异步、流式、JSON 模式与任务感知嵌入

## 适用场景

- 在不锁定单一厂商的前提下切换 LLM 服务商并比较成本
- 一套代码同时调用嵌入、重排序与语音模型
- 接入 LM Studio/Ollama/vLLM 等本地 OpenAI 兼容端点
- 与 LangChain 集成构建应用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Esperanto is a powerful Python library that provides a unified interface for interacting with various Large Language
> L31: - **Unified Interface**: Work with multiple LLM providers using a consistent API
> L34:  - OpenAI-Compatible (LM Studio, Ollama, vLLM, custom endpoints)

## 星数曲线

```mermaid
xychart-beta
    title "lfnovo/esperanto 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-22", "2026-12-27"]
    y-axis "stars" 223 --> 232
    line [224, 225, 226, 228, 229, 230, 231, 231]
```

2026-11-28 224 → 2026-12-27 231（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `48086107acf0` · [字段定义](../../DATASET.md)*
