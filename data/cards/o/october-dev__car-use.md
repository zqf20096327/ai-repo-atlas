# october-dev/car-use

⭐ 21 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/october-dev/car-use) · [官网](https://car-use.dev) · 个人维护

**让 AI agent 通过 OBD-II 读取诊断真实或虚拟汽车**

car-use 是一个供 AI agent 调用的汽车诊断工具：通过 $15 的 OBD-II 适配器（Wi-Fi/USB ELM327 等）读取故障码、传感器数据、VIN、CAN 总线消息，支持 J1939 重型机械解码、行车录制为 CSV、Ed25519 签名录像校验、基于 opendbc 的 20 张 DBC 信号解码，以及默认关闭的运动控制。安装方式为 uv/pip 从 GitHub 安装，agent 通过 shell 运行 Python 脚本或 MCP 服务器调用；无车时可用内置虚拟车模拟 20 余种故障场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 OBD-II 适配器读取故障码、冻结帧、传感器与 VIN
- 内置 20 余种虚拟车模拟场景，无需硬件即可诊断练习
- 内置 comma opendbc 的 20 张 DBC 映射，解码转向/制动/车速等 CAN 信号
- 提供 MCP 服务器供无 shell 的 agent 使用

## 适用场景

- 让 agent 读取故障码并解释发动机故障灯原因
- 买二手车前做 OBD 扫描并核对 VIN
- 录制行车 CAN 数据并解码为真实物理量
- 无车时在虚拟车上演练 agent 诊断流程

## 场景标签

 · 领域:汽车/工具软件

## 证据(README 行号)

> L17: Your AI agent can read your car's error codes, check its sensors and tell you what's wrong. All you need is a $15 p
> L19: Works with Claude Code, Codex, Grok, Grok Bot, Antigravity, Cursor, Muse, Instinct, October, OpenCode, OpenClaw, an
> L180: Your agent sends short Python scripts. The helpers are already loaded. An agent with no shell can use the MCP serv

## 星数曲线

```mermaid
xychart-beta
    title "october-dev/car-use 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6 --> 22
    line [7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 18, 19, 20, 21, 21]
```

2026-11-22 7 → 2026-12-21 21（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7cb06dd9b6f5` · [字段定义](../../DATASET.md)*
