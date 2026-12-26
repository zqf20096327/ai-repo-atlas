# RYOITABASHI/Shelly

⭐ 80 · TypeScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/RYOITABASHI/Shelly) · [官网](https://ryoitabashi.github.io/) · 个人维护

**让 AI agent 在 Android 手机上安全使用设备的本地运行时**

运行在手机上的终端与 agent 运行时：内置 bash、Git、Node.js、Python 等真实二进制，agent 的命令与文件操作经过审批门（可拒绝、按客户端/操作/目标粒度授权）、在手机上留存审计记录；可安装本地模型（llama.cpp）实现飞行模式下离线写作与定时任务，也可经 MCP 让局域网/VPN 内的任意 MCP 客户端连接控制。限制包括：gate 基于模式匹配而非沙箱、仅在一台设备上验证、定时任务依赖厂商后台策略。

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

- 设备端终端与 agent 运行时，无需 PC、中继服务器或 root
- 本地模型（llama.cpp）支持飞行模式下离线聊天与定时写作
- 审批门按客户端/操作/目标限制授权，无人值守时拒绝而非猜测
- MCP 服务器（默认关闭）暴露只读到命令执行的分级工具组

## 适用场景

- 在 Android 手机上让 coding agent 执行 shell 任务并经审批门管控
- 离线定时生成内容（如每日 7 点自动写入草稿）
- 通过 MCP 从同网络的客户端安全地操作手机终端与文件

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L7:  A local-first runtime that lets AI agents use your Android phone safely.
> L14: Shelly is a real terminal and agent runtime that lives on the phone. It is not an assistant. It is the layer your a
> L21: - **Any MCP agent can connect.** The server is off by default.

## 星数曲线

```mermaid
xychart-beta
    title "RYOITABASHI/Shelly 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 75 --> 81
    line [76, 77, 78, 79, 80, 80]
```

2026-11-27 76 → 2026-12-26 80（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d6ca1eb43c3c` · [字段定义](../../DATASET.md)*
