# Tetramatrix/lemonade-python-sdk

⭐ 10 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Tetramatrix/lemonade-python-sdk) · 组织维护

**连接本地 Lemonade LLM 服务器的 Python SDK：聊天/嵌入/语音/图像统一客户端**

封装 Lemonade C++ 后端的 Python 客户端库，为开发者提供与本地运行的 LLM 实例交互的接口。机制上通过扫描 8 个端口自动发现服务器，区分真实 Ollama 与 Lemonade 占用的 11434 端口；提供健康检查、token 用量统计、聊天补全、模型目录读取与基于标签的能力检测。API 覆盖 embeddings（FLM/llamacpp 后端）、Whisper 语音转写、Kokoro TTS、文档重排序、Stable Diffusion 图像生成与带 VAD 的 WebSocket 实时转写。要求 Python 3.8+，以 pip 从本地或 GitHub 安装；embeddings 不支持 ONNX/OGA 后端。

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

- 自动扫描 8 个端口发现 Lemonade 实例并区分 Ollama
- 单一客户端覆盖聊天、embeddings、转写、TTS、重排序、图像生成
- 模型能力标签检测（vision/reasoning/coding 等）与服务器元数据转发
- HuggingFace 缓存检查工具，无需启动服务器即可验证模型安装状态

## 适用场景

- 为本地 Lemonade 实例开发 Python 接入应用
- 构建语义搜索/RAG 流水线（嵌入+重排序）
- 本地运行语音转写、TTS 与图像生成功能
- 管理本地模型目录与下载状态检查

## 场景标签

`图像生成` `语音合成` `RAG` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L8: This SDK provides a clean, pythonic interface for interacting with local LLMs running on Lemonade. It was built to p
> L12: * **Auto-Discovery:** Automatically scans 8 discrete ports (8000, 8020, 8040, 8060, 8080, 9000, 13305, 11434) to fi

## 星数曲线

```mermaid
xychart-beta
    title "Tetramatrix/lemonade-python-sdk 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `7ce140baba8a` · [字段定义](../../DATASET.md)*
