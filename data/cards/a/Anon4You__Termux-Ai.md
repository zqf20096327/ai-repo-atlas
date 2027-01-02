# Anon4You/Termux-Ai

⭐ 223 · Shell · MIT · 推送 2026-09-18 · [GitHub](https://github.com/Anon4You/Termux-Ai) · 个人维护

**Termux 终端 AI 客户端：20+ 提供商聊天/代码/图像生成**

面向 Termux 终端环境的交互式 AI 工具，作为 tgpt（v2.14.0）的封装层运行，提供菜单式界面：聊天、Shell 命令生成、代码生成、Web 搜索、工具调用（含文件操作与 shell 执行）和图像生成六种模式。管理功能包括 API key 加密存储、按提供商自定义模型、OpenAI 兼容自定义端点、会话日志与历史记录。默认提供商 powerbrain 免 API key，无需 root。安装支持一键脚本或 Termux 仓库 pkg 安装。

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

- 六种交互模式：聊天、Shell 命令生成、代码生成、Web 搜索、工具调用、图像生成
- 20+ 提供商，含免 API key 的免费通道与本地 Ollama 接入
- 支持任意 OpenAI 兼容端点（vLLM/LiteLLM/LocalAI 等）
- API key 安全存储、会话日志与历史记录管理

## 适用场景

- 在 Android Termux 终端里与 AI 对话或生成 shell 命令
- 无 API key 情况下通过免费提供商使用聊天与图像生成
- 接入本地 Ollama 模型保护隐私
- 管理多个提供商的 API key 与模型配置

## 场景标签

`聊天机器人` `代码生成` `图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Interactive AI tool for Termux — a perfect wrapper around tgpt with 20+ chat providers, OpenAI-compatible endpoint
> L10: - **Chat**: Interactive conversations
> L93: |**Ollama**|Local models|Privacy|

## 星数曲线

```mermaid
xychart-beta
    title "Anon4You/Termux-Ai 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 210 --> 224
    line [211, 212, 213, 214, 215, 217, 218, 219, 220, 221, 223, 223]
```

2026-12-07 211 → 2027-01-02 223（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `03b4b012ff40` · [字段定义](../../DATASET.md)*
