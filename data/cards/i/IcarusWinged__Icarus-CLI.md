# IcarusWinged/Icarus-CLI

⭐ 3 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/IcarusWinged/Icarus-CLI) · 个人维护

**终端 AI 聊天客户端：连接 Gemini/NVIDIA/Inception/OpenRouter 模型**

基于 Python (textual/httpx) 的极简终端聊天应用，从单一界面访问 Gemini、Inception Labs、NVIDIA 与 OpenRouter 的模型：按 key 拉取实时模型列表并区分免费/付费、流式输出、多行输入框、主题切换、模型称呼名设置。可选让模型运行 Python 代码，默认关闭且每次执行需用户批准。API key 默认存于系统 keyring，无 keyring 环境回退到受限权限文件或环境变量。当前为早期 alpha（v0.1.3），聊天历史与记忆在路线图中尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一终端应用接入 Gemini、Inception Labs、NVIDIA、OpenRouter 模型
- 按 API key 浏览实时模型列表，区分免费与付费
- 可选模型执行 Python 代码，默认关闭且逐次审批
- keyring 存储密钥，无 keyring 环境回退到 keys.json 或环境变量

## 适用场景

- 在终端里与多家提供商的 LLM 聊天
- 没有桌面 keyring 的服务器/容器环境用环境变量接入模型
- 需要人工批准后才运行模型生成代码的安全工作流

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: - Chat with Gemini (Google AI), Inception Labs, NVIDIA and OpenRouter models from one terminal app
> L17: - Optionally let the model run Python code, off by default and only after you approve each run

## 星数曲线

```mermaid
xychart-beta
    title "IcarusWinged/Icarus-CLI 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6ccf9b5ca506` · [字段定义](../../DATASET.md)*
