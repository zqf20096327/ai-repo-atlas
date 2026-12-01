# sparkyideainc/openlolo

⭐ 51 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/sparkyideainc/openlolo) · [官网](https://openlolo.com) · 组织维护

**让 Claude/ChatGPT 通过 MCP 安全操控 iPhone 的口袋 Linux 盒子**

OpenLolo 运行在名为 LoloBox 的口袋尺寸计算机上，与一台 iPhone 配对，通过 Apple CoreDevice 服务实现截屏、触控、打字与硬件按键控制，无需越狱或安装手机端应用。AI 客户端（如 Claude、ChatGPT）经 MCP 协议连接盒子，用户在盒页逐个批准、暂停或撤销连接。仓库包含 Python 盒端服务、React 盒页、Python SDK 与共享 UI 组件；可购买整机或用 Radxa ZERO 3W 自行搭建，安装脚本支持 Debian 13 ARM64 与 Raspberry Pi OS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器将 iPhone 截屏/触控/打字能力暴露给 AI 客户端
- 盒页逐 AI 批准、暂停与撤销连接，随时停止
- 经 CoreDevice 服务控制手机，无需越狱、安装应用或证书
- 提供 Python SDK 供自有代码脚本化操控 iPhone

## 适用场景

- 让 AI 在已登录的应用里代为操作 iPhone
- 不想把密码交给 AI 的远程手机自动化
- 在自有开发板（Radxa/Raspberry Pi）上自建控制盒

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: Your AI (Claude, ChatGPT)  ──  MCP over the internet  ──▶  LoloBox  ──  USB or Wi-Fi  ──▶  Your iPhone
> L21: - **Your AI connects to LoloBox** as an MCP server. You approve each AI on the box page, and

## 星数曲线

```mermaid
xychart-beta
    title "sparkyideainc/openlolo 星数(近 12 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 22 --> 53
    line [25, 28, 35, 37, 38, 24, 49, 50, 49, 50, 51, 51]
```

2026-10-29 25 → 2026-12-01 51（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `12f0e4cded82` · [字段定义](../../DATASET.md)*
