# airiclenz/apogee

⭐ 15 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/airiclenz/apogee) · [官网](https://airiclenz.com) · 个人维护

**终端里的本地 LLM 编码 agent，支持沙箱自治与 MCP**

以 Go 编写的单二进制终端 AI 编码 agent：读取代码、编辑文件、运行命令与测试、使用 git、网页搜索，并可派发并行子 agent。面向本地 LLM 设计（llama.cpp、Ollama、LM Studio、vLLM、Splash），也支持任何 OpenAI 兼容 API 与 Anthropic API。内置七项错误防护机制（修复工具调用、打破循环等）与四种自治模式，无监督 Auto 模式由操作系统沙箱（landlock/seatbelt/受限 token）限定写入范围。支持 MCP 服务器、技能文件、会话回滚与上下文压缩。提供 Homebrew/Scoop/预编译包/源码安装，MIT 许可。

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

- 面向本地 LLM 的错误防护机制（工具调用修复、循环打破、空回复重试等）
- 四种自治模式，Auto 模式由 OS 沙箱（landlock/seatbelt/Windows 受限 token）限定
- 36 个内置工具、并行子 agent、MCP 服务器与技能系统
- 单静态二进制，Windows/macOS/Linux，amd64/arm64，无运行时依赖

## 适用场景

- 离线环境下用本地模型完成代码修改与测试
- 让子 agent 并行处理多个修复任务
- 需要受控无人值守运行编码任务并事后回滚

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **apogee is a free, open-source AI coding agent that runs in your terminal.** You tell it
> L23: |**What**|A terminal AI coding agent: reads, edits, runs, tests, uses git, searches the web, delegates to sub-agent

## 星数曲线

```mermaid
xychart-beta
    title "airiclenz/apogee 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-27", "2027-01-02"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 13, 14, 15, 15]
```

2026-12-04 12 → 2027-01-02 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d320910599ed` · [字段定义](../../DATASET.md)*
