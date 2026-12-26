# malakhovskiy/aiq

⭐ 6 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/malakhovskiy/aiq) · [官网](https://github.com/malakhovskiy/aiq#readme) · 个人维护

**终端一行命令询问 AI 模型的零依赖 CLI 工具**

aiq 是一个单一用途的命令行工具：把问题发送到任意 OpenAI 兼容的 /chat/completions 端点并流式打印回答。仅依赖 Python 标准库，无守护进程、无遥测、无自有账号，使用用户自行配置的 provider 与密钥。内置四个 provider 预设，支持 TOML 配置文件分层、思维链开关、stdin 管道输入、JSON 输出、退出码，并支持把模型生成的命令直接接入 shell 执行（含 Windows PowerShell/cmd）。需 Python 3.11+，提供 pip/pipx/源码三种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零第三方依赖，仅需 Python 标准库
- 内置 openai/openrouter/ollama/lmstudio 四个 provider 预设
- 支持管道输入、JSON 输出、真实退出码与 shell 命令模式
- 密钥支持环境变量、文件、密码管理器命令多种来源

## 适用场景

- 在终端一行命令向 LLM 提问并流式获取回答
- 把日志/文件内容通过管道发给模型解读
- 让模型生成 shell 命令并直接执行
- 对接团队自建的 OpenAI 兼容网关或本地推理服务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: `aiq` is a single-purpose command line tool: it sends your question to any
> L19: - **Works with anything that speaks `/chat/completions`**: OpenAI, OpenRouter,
> L124: |Name|Default `base_url`|Key|Default model|

## 星数曲线

```mermaid
xychart-beta
    title "malakhovskiy/aiq 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-26"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-18 4 → 2026-12-26 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ce96d114c57b` · [字段定义](../../DATASET.md)*
