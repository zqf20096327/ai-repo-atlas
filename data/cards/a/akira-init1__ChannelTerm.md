# akira-init1/ChannelTerm

⭐ 641 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/akira-init1/ChannelTerm) · 个人维护

**让人与 AI 客户端共享串口/SSH 终端的调试工具**

用 Go 编写的终端共享工具：本地运行 Host，把串口或 SSH 终端会话通过 MCP 暴露给外部 AI 客户端，人与 AI 可读取同一设备输出并轮流操作板卡，AI 命令在本地以 AI 块标注。功能覆盖 GDB 调试、内核诊断、SHA-256 校验的文件传输、SFTP/SCP、多板多会话 Host 隔离与后台/开机自启。提供 Windows/Linux/macOS 二进制安装，另有 Skills 按调试任务划分。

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

- 通过 MCP（HTTP/stdio）接入 Codex、Claude Code 等客户端共享终端会话
- 串口/SSH/SCP 传输，SHA-256 校验，GDB 与内核诊断 Skills
- 多板调试：单 Host 五会话，或按项目隔离多 Host
- 支持 U-Boot 中断、诊断 ZIP 导出、会话 Keep 与空闲超时策略

## 适用场景

- 让 AI 客户端帮忙调试开发板串口输出与驱动问题
- 与 AI 轮流操作同一 SSH 会话排查 Linux 板卡
- 短启动窗口下让 Agent 中断 U-Boot 并验证提示符
- 多项目板卡按 Host 隔离共享调试

## 场景标签

 · 领域:开发者工具/嵌入式调试

## 证据(README 行号)

> L12: ChannelTerm lets you and your AI client share a live serial or SSH terminal. Read the same device output, follow AI
> L218: ## ⭐ Connect an AI client
> L224: Press Enter to select HTTP, then reload the detected clients (Codex, Claude Code, OpenCode or Zoo Code). Keep the 

## 星数曲线

```mermaid
xychart-beta
    title "akira-init1/ChannelTerm 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 303 --> 671
    line [333, 351, 367, 386, 408, 431, 453, 471, 495, 508, 534, 545, 509, 508, 513, 511, 523, 541, 560, 592, 612, 641]
```

2026-11-27 333 → 2026-12-26 641（+308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6822917b1fc5` · [字段定义](../../DATASET.md)*
