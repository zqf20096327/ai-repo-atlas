# jerry-token/serialbot

⭐ 46 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/jerry-token/serialbot) · [官网](http://serialbot.aiany.cc/) · 个人维护 · 中文 README

**给嵌入式开发者的内置 MCP 串口助手，让 AI Agent 读写调试开发板**

用 Rust 与系统 WebView 构建的轻量跨平台串口调试助手（Windows/macOS/Linux/树莓派），内置 MCP 服务器，使 Claude Code、Claude Desktop 等 Agent 可列出并打开端口、发送数据、等待应答、操作 DTR/RTS，并读取 Modbus RTU/SLCAN 等解码结果。每次端口操作需用户批准，Agent 发送的行在日志中标记 AI。自身也是完整串口工具：多端口、TCP/UDP、绘图、终端模式、XMODEM/YMODEM 传输、自定义协议 TOML 解码与测试序列脚本。当前为 Beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MCP 服务器，Agent 可开关端口、收发数据、等待匹配行
- 端口操作需用户批准，Agent 操作在日志中标记 AI
- io.wait_for/log.query 等工具减少进入模型上下文的字节数
- 无 AI 时也是完整串口工具：绘图、协议解码、测试序列、XMODEM/YMODEM

## 适用场景

- 让编码 Agent 自行烧录固件、读串口日志并验证运行结果
- 通过 Modbus/SLCAN 解码直接查看帧字段而无需逐字节分析
- 日常多端口串口调试、热插拔会话保持与波特率探测

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L45: - 🧰 **A complete serial tool, even without AI**: live plots, test sequences and XMODEM / YMODEM transfers; decoding
> L82: - 🤖 A built-in MCP server lets Claude Code, Claude Desktop and other agents list and open ports, send data, wait fo

## 星数曲线

```mermaid
xychart-beta
    title "jerry-token/serialbot 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 49
    line [14, 17, 18, 21, 25, 26, 29, 30, 32, 39, 40, 41, 44, 45, 46, 46]
```

2026-11-29 14 → 2026-12-28 46（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `73a09a9543b1` · [字段定义](../../DATASET.md)*
