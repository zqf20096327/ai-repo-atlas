# kamaludu/bash4llm

⭐ 68 · Shell · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/kamaludu/bash4llm) · [官网](https://kamaludu.github.io/bash4llm/) · 个人维护

**给开发者用 Bash 直接调用 LLM API 的安全命令行封装**

以单个 Bash 脚本（v2.9.0.0）封装 LLM API 调用，内置 Groq（OpenAI 兼容）驱动，可通过模块扩展接入 gemini、huggingface、mistral、openrouter 及本地模块。提供 CLI 与 TUI REPL 两种 Bash 原生交互模式，另有可选的 Python (FastAPI) 本地 WebApp GUI。安全机制包括 API 密钥 OpenSSL 加密 Vault、文件系统隔离、输出净化与 SML 结构化输出校验。CLI/TUI 无需 Python/Node 运行时，WebApp 需 Python ≥3.10；排除 Bash <4.0 与非 Bash shell。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 Bash 脚本调用 LLM API，支持 CLI/TUI REPL 与流式输出
- API 密钥 AES-256-CBC 加密 Vault（Encrypt-then-MAC）与网络传输隔离
- 多 provider 模块化扩展：gemini/huggingface/mistral/openrouter/本地模块
- SML v2.0 结构化输出校验与 ECMA-48/Bidi/UTF-8 输出净化

## 适用场景

- 在纯终端或 Termux 环境里用 Bash 脚本调用 LLM API
- 把 LLM 调用嵌入需要可校验结构化输出的 shell 自动化流程
- 在无 Python/Node 运行时的环境中使用命令行 LLM 客户端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: Wrapper in ambiente Bash (`v2.9.0.0`) per l'interfacciamento sicuro con API LLM. Integra un provider predefinito (`
> L21: Il Core del progetto (`./bash4llm`) è un singolo script Bash autonomo basato sulle sole dipendenze di sistema stand

## 星数曲线

```mermaid
xychart-beta
    title "kamaludu/bash4llm 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-02"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-12-04 67 → 2027-01-02 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ed29d83eb050` · [字段定义](../../DATASET.md)*
