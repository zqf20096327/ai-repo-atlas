# akari-sora/xiaomi-router-cli

⭐ 8 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/akari-sora/xiaomi-router-cli) · [官网](https://gitlab.com/aa22396584/xiaomi-router-cli) · 个人维护

**在终端或 AI agent 中管理小米路由器的 CLI + MCP 服务器**

零依赖的 Python CLI（仅标准库，Python 3.8+）与 stdio MCP 服务器，通过 MiWiFi/LuCI Web API 管理小米路由器：查看状态、mesh、设备、Wi-Fi、端口转发、DHCP 预留、UPnP、QoS、安全审计等。所有写操作遵循计划—确认—回读流程，写入前支持 --dry-run。登录采用 nonce 方案不传明文密码，支持密码文件、macOS 钥匙链存储，多次失败有防锁定设计。另含网络识别功能（网关类型、MAC 厂商、局域网探测）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 Python CLI 与 stdio MCP 服务器双形态
- 写操作统一走计划、确认、回读流程（--dry-run/--yes）
- nonce 登录方案：密码不落日志，支持 600 权限密码文件与 macOS 钥匙链
- 针对路由器防锁定机制：单次登录请求、跨进程串行化

## 适用场景

- 在终端管理小米路由器的端口转发、DHCP 预留与 UPnP
- 把路由器交给 Claude Code/Cursor 等 agent 用自然语言执行配置变更
- 导出脱敏 JSON 快照用于技术支持排障
- 对本机网络做安全审计（Wi-Fi 加密、固件、UPnP 检查）

## 场景标签

 · 领域:网络工具/家庭网络管理

## 证据(README 行号)

> L13: `xiaomi-router` is a zero-dependency Python CLI (standard library only, Python 3.8+) and stdio MCP server for Xiaom
> L25: Paste this into Claude Code, Codex, Cursor, Gemini CLI or any tool-using agent, on a machine on the router's LAN:

## 星数曲线

```mermaid
xychart-beta
    title "akari-sora/xiaomi-router-cli 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-17 6 → 2026-12-30 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1b3ea844e702` · [字段定义](../../DATASET.md)*
