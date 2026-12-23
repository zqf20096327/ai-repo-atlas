# akira-init1/ChannelTerm

⭐ 560 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/akira-init1/ChannelTerm) · 个人维护

**人与 AI agent 共享串口/SSH 终端的调试工具**

Go 编写的 CLI 工具，让人与 MCP 客户端共享同一串口或 SSH 终端会话：双方读取相同设备输出，AI 命令以独立块显示，写租约机制实现轮换操作。支持多 Host 并行管理多块开发板的独立会话、SHA-256 校验的串口文件传输、SFTP/SCP、SSH 密钥管理，以及串口桥/网络/托管 GDB 三种远程调试路径。通过 Releases 压缩包分发，无需安装 Go，注册 AI 客户端为可选步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 连接外部 AI 客户端，共享实时串口/SSH 终端
- 写租约机制：AI 命令完成后人才可输入，AI 写入以独立块显示
- 一个 Host 管理五个独立会话，支持多 Host 并行调试多块板子
- 串口文件传输带 SHA-256 校验，另有 SFTP/SCP 独立连接

## 适用场景

- 让 AI 客户端协助调试开发板的串口控制台
- 在 U-Boot 短启动窗口内由 Host 自动中断并验证提示符
- 人与 AI 轮流在共享 SSH 会话中操作板子
- 跨多台设备并行调试并按别名定位会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Debug your board with AI. Stay in the same terminal.**
> L7: ChannelTerm lets you and your AI client share a live serial or SSH terminal. Read the same device output, follow AI 
> L167: cterm init --mcp

## 星数曲线

```mermaid
xychart-beta
    title "akira-init1/ChannelTerm 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 226 --> 590
    line [256, 285, 319, 333, 351, 367, 386, 408, 431, 453, 471, 495, 508, 534, 545, 509, 508, 513, 511, 523, 541, 560]
```

2026-11-24 256 → 2026-12-23 560（+304）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b8cf8a09c45a` · [字段定义](../../DATASET.md)*
