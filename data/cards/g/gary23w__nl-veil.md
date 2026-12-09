# gary23w/nl-veil

⭐ 119 · Zig · MIT · 推送 2026-12-07 · [GitHub](https://github.com/gary23w/nl-veil) · [官网](https://veil.garrettstimpson.ca/) · 个人维护

**面向开发者的本地多智能体 AI 编程桌面应用，带持久项目记忆**

the Veil 是一个开源桌面应用，用于在本地与 AI 协作编写软件：用户下达任务，多个专家智能体（swarm）在同一共享工作目录中并行分工、相互审查并合并结果，且通过 memory engine 跨会话保留项目知识与已验证的修复方案。单个 Zig 二进制内置推理引擎与 GGUF 内置模型（the-veil-12b，需单独下载），也可指向 Ollama 或 OpenAI 兼容端点；工具 belt 约 58 个工具，其中部分依赖 PATH 上的 Python（部分检查用 Node），缺失时智能体可自行安装。MIT 许可，支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个专家智能体共享工作目录并行构建并协调结果
- 跨会话持久的记忆引擎与经验证的修复 playbook
- 单 Zig 二进制内置推理引擎，可下载并离线运行 12B GGUF 模型
- 约 58 个工具（文件/shell/测试/网络/OCR/MCP 等）与 Lua 插件

## 适用场景

- 用本地模型离线进行智能体编程，不依赖 API key
- 把一个开发任务拆给多个并行智能体协作完成
- 让工具记住项目测试命令与历史修改，跨会话续用

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: the Veil (nl-veil) is an open-source desktop app for building software with AI. Give it a task,
> L62: **A desktop app for agentic coding, called the Veil.** You download one file, run it, and a native
> L81: **Local inference, with optional cloud connections.** One Zig binary carries the whole thing: the desktop app,

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/nl-veil 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 105 --> 120
    line [106, 107, 112, 114, 113, 114, 113, 114, 115, 116, 118, 119, 118, 117, 118, 119, 119]
```

2026-11-10 106 → 2026-12-09 119（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `1d603afff77f` · [字段定义](../../DATASET.md)*
