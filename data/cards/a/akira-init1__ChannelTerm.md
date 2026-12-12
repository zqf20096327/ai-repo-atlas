# akira-init1/ChannelTerm

⭐ 545 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/akira-init1/ChannelTerm) · 个人维护

**为人类与 AI Agent 共享串口/SSH 终端会话的调试工具**

以 GUI（Electron）与 CLI 形式提供的串口和 SSH 终端，核心机制是把一个串口/SSH 会话同时开放给人类终端与经授权的 AI/MCP 客户端，双方各自持有独立输出游标。Agent 通过独立凭证、细粒度授权（读写、文件传输、GDB、U-Boot 等审批项）访问会话，默认手动连接、写入默认禁用，支持人接管时暂停 Agent 输入与权限撤销。另提供 GDB 集成调试、SHA-256 校验文件传输与诊断 ZIP 导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人类 CLI 与 AI/MCP 客户端共享同一串口或 SSH 会话，各持独立输出游标
- Agent 独立凭证与细粒度授权：读写、SFTP/SCP、GDB（rsp）、U-Boot（uboot）等可分别批准与撤销
- Master Valve 总开关与人工接管机制，接管期间 Agent 输入暂停且不重放
- 通过 MCP 接入 Codex/Claude Code 等 Agent，并提供 cterm-serial-debug Agent Skill

## 适用场景

- 嵌入式开发中让 AI Agent 与人共用同一串口调试设备输出
- 通过 GDB 让 AI 设置断点、单步调试 Linux 程序
- 在共享会话中用 SFTP/SCP 传输固件与日志文件
- 调试 U-Boot 短启动窗口并导出诊断包

## 场景标签

 · 领域:开发者工具/嵌入式调试

## 证据(README 行号)

> L7: Use the GUI or CLI on Windows, Linux or macOS without an AI client. Through MCP, an authorized Agent can read a term
> L37: - **Share the console:** human CLI and AI/MCP clients use one serial or SSH Session.
> L116: a configured HTTP MCP client can use `http://127.0.0.1:37099/mcp` and operate the same `SER-1`.

## 星数曲线

```mermaid
xychart-beta
    title "akira-init1/ChannelTerm 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 105 --> 585
    line [145, 151, 158, 172, 190, 204, 213, 222, 238, 256, 285, 319, 333, 351, 367, 386, 408, 431, 453, 471, 495, 508, 534, 545, 545]
```

2026-11-13 145 → 2026-12-12 545（+400）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b7f0075238b8` · [字段定义](../../DATASET.md)*
