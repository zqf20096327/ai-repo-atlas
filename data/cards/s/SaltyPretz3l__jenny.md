# SaltyPretz3l/jenny

⭐ 48 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/SaltyPretz3l/jenny) · 个人维护

**本地优先桌面 AI 编程助手：用本地模型读写审查代码**

MIT 许可的 Electron 桌面应用，面向在自己机器上跑本地模型的开发者：打开项目文件夹后可就代码提问、审查 Jenny 建议的文件修改，并在工作区内编辑文件、运行调试器和终端。模型侧支持内置 llama-server 运行 GGUF、使用 Ollama 或连接已有的 vLLM 服务器，云服务商为可选项。另提供 Team 功能：多人共享项目与模型，同一聊天中协作审查修改并查看 diff，团队上限八人，由宿主机存储共享项目。Windows 提供安装包（未签名），Linux/Mac 为实验性，可从源码运行。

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

- 打开项目文件夹即可提问并审查建议的代码修改（diff）
- 支持内置 llama-server 运行 GGUF、Ollama 及自建 vLLM 服务器
- Team 功能：最多八人共享模型与项目，同一聊天协作审查修改
- 桌面工作区内编辑文件、运行调试器与终端

## 适用场景

- 在新项目里让本地模型讲解代码结构与入手文件
- 在本地审查 AI 建议的代码修改后应用
- 朋友间共享一台高性能主机的模型协同改代码

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Jenny is a free, MIT-licensed desktop app for working on code with local models. Open a folder, ask a question about
> L5: You can run a GGUF with the built-in `llama-server`, use Ollama, or connect to a server you already run, including v

## 星数曲线

```mermaid
xychart-beta
    title "SaltyPretz3l/jenny 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-12-03 47 → 2027-01-02 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `28280cc97c67` · [字段定义](../../DATASET.md)*
