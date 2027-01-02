# mattyspangler/AgentFlipper

⭐ 60 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/mattyspangler/AgentFlipper) · 个人维护

**让 AI agent 通过 MCP 控制本机 USB 连接的 Flipper Zero**

一个在本地运行的 MCP 服务器，通过 USB 连接 Flipper Zero，将其 Sub-GHz 收发、NFC/RFID、红外、GPIO、存储与应用工具以 MCP 接口暴露给 AI agent。启动 shim 会自动拉起 flipperd，默认串口为 /dev/ttyACM0，可在 mcp_flipper/config.yaml 中配置 flipper.port 或设为 auto。无线电收发功能默认禁用，需在配置中显式允许；README 要求使用者遵守当地法律并仅对拥有或获授权的系统进行渗透测试。文档含最小演示、服务器指南与命令参考，采用 GPLv3+ 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 暴露 Sub-GHz 收发、NFC/RFID、IR、GPIO、存储与应用工具
- 本地 USB 运行，shim 自动启动 flipperd，端口可配置或 auto
- 无线电操作默认禁用，需配置文件显式允许
- 提供最小演示、详细服务器指南与命令参考文档

## 适用场景

- 让 Claude Code 等 MCP 客户端代理操作 Flipper Zero 的无线与 NFC 功能
- 对自有或获授权设备做渗透测试时由 agent 执行硬件操作
- 只接收模式的 Sub-GHz 频谱扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: An MCP server for controlling a Flipper Zero from AI agents. It runs locally over USB and exposes Sub-GHz receive an
> L20: The shim auto-starts `flipperd`. The default port is `/dev/ttyACM0`; set `flipper.port` in `mcp_flipper/config.yaml

## 星数曲线

```mermaid
xychart-beta
    title "mattyspangler/AgentFlipper 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-12-26 58 → 2027-01-02 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4ca742febfa7` · [字段定义](../../DATASET.md)*
