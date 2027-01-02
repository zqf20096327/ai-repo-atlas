# paulrobello/parllama

⭐ 503 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/paulrobello/parllama) · 个人维护

**管理 Ollama 及多家云 LLM 的终端 TUI 客户端**

基于 Textual 和 Rich 构建的终端 TUI 应用，用于管理和使用 Ollama 模型，也可接入 OpenAI、Anthropic、Groq 等云服务商。功能覆盖多 provider 接入、会话保存导出、自定义提示词库、模型拉取/删除/量化（含 HuggingFace 模型经 Docker 量化）、图像对话、记忆系统与加密密钥库。跨 Windows/macOS/Linux/WSL 运行，需 Python 3.11+ 与已运行的 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 接入：Ollama、OpenAI、Anthropic、Groq、XAI、OpenRouter、Deepseek、LiteLLM
- 模型管理：拉取、删除、复制、创建与原生 Ollama 量化
- 会话管理与 Markdown 导出、LLM 自动命名
- PBKDF2+AES-GCM 加密 secrets vault 存放 API 密钥

## 适用场景

- 在终端里管理和切换本地 Ollama 模型
- 用同一个界面访问多家云 LLM 服务
- 从 HuggingFace 下载模型并量化后导入 Ollama
- 在 Windows WSL 下连接远程 Ollama 实例

## 场景标签

`聊天机器人` `模型网关` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L6: PAR LLAMA is a TUI (Text UI) application designed for easy management and use of Ollama based LLMs. (It also works w
> L15: - **Multi-Provider Support**: Seamlessly work with Ollama, OpenAI, Anthropic, Groq, XAI, OpenRouter, Deepseek, and 

## 星数曲线

```mermaid
xychart-beta
    title "paulrobello/parllama 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 499 --> 504
    line [500, 501, 502, 503, 503]
```

2026-12-04 500 → 2027-01-02 503（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `df922d608c24` · [字段定义](../../DATASET.md)*
