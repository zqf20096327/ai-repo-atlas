# microsoft/cpp-language-server

⭐ 67 · MIT · 推送 2026-11-05 · [GitHub](https://github.com/microsoft/cpp-language-server) · 组织维护

**为 GitHub Copilot CLI 提供 C++ 代码智能的语言服务器插件**

Microsoft 出品的 C++ 语言服务器，将 Visual Studio 与 VS Code 使用的 C++ 代码智能带入 GitHub Copilot CLI，支持 Windows、macOS 和 Linux。功能包括符号搜索与语义导航，为 agent 提供 LSP 工具以理解 C++ 代码库。通过 copilot-plugins marketplace 安装插件并自动更新，也可用 npx 运行；使用前需 GitHub Copilot 订阅并生成 compile_commands.json。目前处于 preview 阶段，且默认收集遥测数据，可按文档关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 为 Copilot CLI 提供 LSP 工具（符号搜索、语义导航）
- 复用 Visual Studio/VS Code 的 C++ 代码智能（WCI）
- 通过 copilot-plugins marketplace 安装并自动更新
- 支持 CMake/MSBuild 项目生成 compile_commands.json

## 适用场景

- 在 Copilot CLI 中让 agent 语义导航大型 C++ 代码库
- 为 bullet3 等 C++ 项目补齐符号级代码理解能力
- CMake 或 MSBuild 项目接入 LSP 工具链

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Microsoft C++ Language Server** brings the same C++ code intelligence used in Visual Studio and VS Code to GitHub 
> L19: 1. Install the `cpp-language-server` plugin from the copilot-plugins marketplace. From within GitHub Copilot CLI, r
> L31: 6. Use GitHub Copilot CLI like normal, now with enhanced C++ capabilities. To nudge the agent to use the tools, try

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/cpp-language-server 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-20", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 54 --> 68
    line [55, 56, 59, 62, 63, 65, 66, 67, 67]
```

2026-11-02 55 → 2026-12-06 67（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `691ce8e0d13e` · [字段定义](../../DATASET.md)*
