# mingzi206-gh/AetherHub

⭐ 164 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/mingzi206-gh/AetherHub) · [官网](https://github.com/mingzi206-gh/AetherHub/releases) · 个人维护 · 中文 README

**多引擎模型部署与 OpenAI/Anthropic 统一网关的自托管编排器**

AetherHub 将本地 GPU、Apple Silicon、SSH 服务器与多个免费云 GPU 平台汇成一个算力池，通过预设或 Hugging Face/ModelScope 链接一键部署模型（llama.cpp、vLLM 等引擎），并暴露本地 /v1 统一网关（OpenAI + Anthropic + Responses + Embeddings/Images/Audio 格式）与本地 MCP 服务器。以 PyPI 包分发，支持桌面窗口、Web UI 与无头 CLI，内置付费 GPU 确认护栏与密钥脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合免费云 GPU（ModelScope 192 GB、Radeon Cloud、Kaggle、Colab 等）与本地硬件为一个算力池
- 单一 127.0.0.1:18090/v1 网关，兼容 OpenAI/Anthropic/Responses 格式并附带本地 MCP 服务器
- aetherhub run 命令零配置连接 Claude Code / Codex CLI，agent install 一键注册 MCP 与 SKILL.md
- 12 个 MCP 工具覆盖状态检查、部署规划、推理分载与云任务管理

## 适用场景

- 无本地 GPU 时用免费云 GPU 部署开源模型供编码 agent 调用
- 为多个 AI 桌面工具提供统一的本地 API 端点与密钥管理
- 通过 MCP 让 agent 代为部署、检查和释放云 GPU 资源

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L22: - **One Local Endpoint for Every AI Tool**: Exposes a single `http://127.0.0.1:18090/v1` gateway (OpenAI + Anthropi
> L109: |`aetherhub serve [--daemon] [--port 18090]`|Run headless gateway & API server|

## 星数曲线

```mermaid
xychart-beta
    title "mingzi206-gh/AetherHub 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 166
    line [6, 62, 94, 152]
```

2026-12-24 6 → 2026-12-27 152（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1d2f75c05036` · [字段定义](../../DATASET.md)*
