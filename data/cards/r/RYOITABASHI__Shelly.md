# RYOITABASHI/Shelly

⭐ 82 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/RYOITABASHI/Shelly) · [官网](https://ryoitabashi.github.io/) · 个人维护

**让 AI agent 在 Android 手机上安全执行任务的本地终端运行时**

面向 Android 的本地优先终端应用，内置 agent 运行时：提供 shell、Git、Node.js、Python、定时任务等本地能力，AI agent（如 Codex、Claude Code）通过其权限门使用手机。安全机制包括分级审批（拒绝/询问/限制外部发起的运行）、审计记录与 STOP ALL。无中继服务器、无需 root。另支持 llama.cpp 本地模型离线写作、MCP 服务器接入外部客户端。APK 约 700 MB，需 arm64 与 Android 7.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地终端内含 agent 运行时，shell/Git/Node.js/Python/定时任务在手机上运行
- 分级权限门：拒绝危险命令、审批越权操作、限制外部发起的运行
- llama.cpp 本地模型支持离线聊天与写作（飞行模式、锁屏、定时）
- MCP 服务器（默认关闭）供手机内或其他设备上的 agent 客户端接入

## 适用场景

- 在无 PC 的情况下让 AI agent 在手机上完成生成页面等任务
- 设置每日定时任务让 agent 离线自动写文案
- 通过 MCP 让电脑上的客户端在手机上执行命令前获得审批

## 场景标签

`编码 Agent` `AI 写作` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L20: Shelly is a real terminal with an agent runtime inside. Your agents go through it to use the phone, within the limi
> L27: - **Any MCP agent can connect.** The server is off by default.
> L105: ## Connect an agent over MCP

## 星数曲线

```mermaid
xychart-beta
    title "RYOITABASHI/Shelly 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-25", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 77 --> 83
    line [78, 79, 80, 81, 82, 82]
```

2026-12-04 78 → 2027-01-02 82（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b1b3f9d2f80e` · [字段定义](../../DATASET.md)*
