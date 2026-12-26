# enkhbold470/bci-mcp

⭐ 27 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/enkhbold470/bci-mcp) · [官网](https://enkhbold470.github.io/bci-mcp/) · 个人维护

**把 EEG 脑电状态接入 Claude 与 MCP 客户端的服务器**

基于 FastMCP 的 Model Context Protocol 服务器，将 EEG 信号转换为 focus、calm、attention 等带功率指标数值供 Claude 等客户端读取。设备接入统一用 URI scheme：synthetic 模拟源、OpenBCI/Muse（经 BrainFlow）、NeuroFocus（串口/BLE）、LSL 流、串口与录像回放；提供 14 个 MCP 工具、CLI（stream/record/play/neurofeedback/dashboard）与 Web 仪表盘。指标为文献来源的频段功率比值，声明非临床用途；支持 PyPI 与 npm 安装，也可部署到 Manufact Cloud 为远程 MCP 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 URI scheme 覆盖模拟源、OpenBCI/Muse、NeuroFocus、LSL、串口与文件回放
- 14 个 MCP 工具与 brain:// 资源、interpret_brain_state 提示
- synthetic:// 无硬件即可测试完整 MCP 链路
- 录像/回放与神经反馈训练（record/neurofeedback 命令）

## 适用场景

- 让 Claude 读取我的专注度并解释趋势、调整神经反馈会话
- 为运动障碍用户做脑信号的对话式前端（无障碍辅助）
- 针对不同 EEG 设备做可复现的实验原型与研究
- 无头环时先用模拟信号体验整条链路

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Real Model Context Protocol server for EEG. Python on the backend. Plug into Claude Desktop, Claude Code, or Cursor.
> L33: You have an EEG signal. This turns it into numbers Claude can read: focus, calm, attention, band powers, signal qua
> L258: Stdio server built with FastMCP (official MCP Python SDK).

## 星数曲线

```mermaid
xychart-beta
    title "enkhbold470/bci-mcp 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 22 --> 28
    line [23, 25, 26, 27, 27]
```

2026-11-27 23 → 2026-12-26 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `cad770b58f2f` · [字段定义](../../DATASET.md)*
