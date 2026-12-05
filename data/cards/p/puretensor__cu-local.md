# puretensor/cu-local

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/puretensor/cu-local) · 组织维护

**让 ChatGPT Computer Use 插件调用自托管本地模型运行**

一个单文件 Python 工具，将 ChatGPT.app 的 Codex Computer Use 插件指向用户自托管的服务器端模型（如 vLLM 上的 DeepSeek），替代默认仅支持 OpenAI 模型的路径。它通过两处机制工作：将 Codex 每步约 140k token 的完整配置精简为仅 Computer Use 工具的最小配置（首步约 8k token）；为只部分支持 Responses API 的本地服务器提供到 /v1/chat/completions 的本地翻译 shim。要求 macOS 15+、ChatGPT.app、系统 python3 及可达的模型服务器。不改 ChatGPT.app 本体，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Responses→Chat 协议 shim 使 llama-server/Ollama 等服务器可承载 Codex 工具调用
- 构建 ~/.cu-local 独立 Codex home，仅保留 Computer Use 工具，首步约 8k token
- 内置 cu-local bench 基准与机器校验，doctor 命令检查环境并推荐设置
- 单 Python 文件，仅用标准库实现

## 适用场景

- 在 Mac 上用自托管 DeepSeek/VL 模型驱动 Computer Use 完成桌面任务
- 填单、计算器、文件保存等多步 GUI 自动化操作
- 为 Responses API 兼容性不足的本地推理服务器做协议转换

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: The Computer Use plugin in ChatGPT.app is one of the best ways to let a model operate a Mac. It reads each app's acc
> L9: Without cu-local, two things go wrong when you try this. **Every step carries your entire Codex setup**: your instru
> L63: - **A Responses-API shim for servers that need one.** If your server's `/v1/responses` can't carry Codex's namespac

## 星数曲线

```mermaid
xychart-beta
    title "puretensor/cu-local 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `06b3c86d6dd2` · [字段定义](../../DATASET.md)*
