# timwuhaotian/killi

⭐ 61 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/timwuhaotian/killi) · [官网](https://timwuhaotian.github.io/killi/) · 个人维护

**终端里的开源 AI 编码 Agent，Rust 单二进制实现**

用 Rust 编写的终端 AI 编码 Agent，以单一原生二进制分发，支持 macOS/Linux/Windows 的 x64 与 arm64。读取代码文件、执行修复任务等编辑操作，提供子代理/集群、计划模式、MCP、skills、hooks、AGENTS.md 与会话间通信等机制，通过固定系统提示与追加式历史提升缓存命中。通过 brew、install.sh 脚本或 cargo 从源码安装。README 明示命令与编辑默认不经批准执行，无 LSP，属早期软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制（约 8.8–11.5 MB）无运行时依赖，启动 <10 ms
- 支持 OpenAI 兼容、Anthropic 兼容及 OpenAI Responses 模型，含 ChatGPT 订阅登录
- 完整 Agent 工具集：subagents/swarms、plan mode、MCP、skills、hooks、AGENTS.md、undo
- macOS /skydive 悬浮面板支持文本与语音指令（Apple 本地语音识别）

## 适用场景

- 在终端中让 AI 直接修复失败测试或改动代码
- 用子代理与计划模式管理多步编码任务
- 在低内存设备上运行终端编码 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Fast, tiny, open-source AI coding agent for your terminal. Rust. macOS + Linux + Windows x64 and arm64.
> L69: - **Full agent kit:** subagents/swarms, plan mode, MCP, skills, hooks, `AGENTS.md`, memory, background tasks, undo.

## 星数曲线

```mermaid
xychart-beta
    title "timwuhaotian/killi 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 55 --> 62
    line [56, 57, 58, 59, 60, 61, 61]
```

2026-12-04 56 → 2027-01-02 61（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7075a3f514c3` · [字段定义](../../DATASET.md)*
