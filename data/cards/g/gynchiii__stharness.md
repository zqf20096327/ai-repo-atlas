# gynchiii/stharness

⭐ 23 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gynchiii/stharness) · 个人维护

**本地终端优先的 Rust 编码 agent，连接自托管模型服务器**

单一 Rust 二进制的终端编码 agent，含零框架 TrueColor TUI 与本地后台守护进程（默认 127.0.0.1:7333），会话记录与工具调用均留在本机。需自行提供模型服务器（llama-server、llama.cpp router、Basalt 或任意 OpenAI chat/responses 兼容端点，亦支持 anthropic 协议）。功能覆盖多 agent/多模型会话、MCP 服务器接入、git 面板、权限控制（默认逐次询问）、子 agent 委派、记忆文件与定时任务，并带 stharness-eval 基准运行器。支持会话范围限定在单一项目文件夹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制 + 无 TUI 框架的 raw ANSI/termios 终端界面，9 内置 TrueColor 主题
- MCP 服务器接入（stdio/Streamable HTTP），TUI 内检查与开关
- 多 agent 会话可同时运行不同模型，支持 subagent 委派与消息通信
- 工具调用权限分级（逐次询问/allowlist/full），每轮 /undo 文件快照

## 适用场景

- 在终端里用本地模型进行编码辅助，数据不出本机
- 通过 MCP 与内置工具让 agent 读写项目文件并执行命令
- 为不同项目配置不同模型与规则的 agent
- 用 stharness-eval 运行确定性基准并记录 JSONL 轨迹

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A terminal-first local coding agent that talks to a model server you host.
> L20: You need a reachable model server: a `llama-server`, a llama.cpp router,

## 星数曲线

```mermaid
xychart-beta
    title "gynchiii/stharness 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `75dcd155f8d9` · [字段定义](../../DATASET.md)*
