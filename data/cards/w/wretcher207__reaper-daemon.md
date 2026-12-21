# wretcher207/reaper-daemon

⭐ 52 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/wretcher207/reaper-daemon) · [官网](https://www.deadpixeldesign.com/workflows/reaper-daemon/) · 个人维护

**让 AI agent 通过 MCP 驱动 REAPER 做 DAW 混音的桥接服务**

由 Lua 桥接脚本与 Python 工具组成的 REAPER MCP 服务器与文件桥：agent 在文件夹放入 JSON 命令文件，REAPER 内的 Lua 脚本执行并写回结果，核心功能无需网络端口与 REAPER 扩展。支持读取全部插件与参数、以真实单位设置 FX 值、写自动化，verify_change 在改动前后采集音频做响度/频谱/动态测量。每个操作处于 REAPER undo 块内。需 Python 3.10+，核心无 pip 依赖；渲染采集默认关闭，测量需 SWS 扩展。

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

- 文件交换协议：JSON 命令进、结果出，无网络端口与 REAPER 扩展依赖
- verify_change 在混音动作前后采集并测量响度、频谱与动态
- 可选 stdio MCP 服务器（reaper_mcp.py）供 Claude Desktop 等 MCP 客户端调用
- 仓库同时是 Claude 插件，附带 7 个技能（编曲、鼓编程、贝斯/吉他声部等）

## 适用场景

- 让 Claude 等 agent 读取工程中的插件参数并执行混音调整
- 用自然语言请求如'人声降 2.5 dB'并通过测量验证改动
- 通过鼓 DSL 与采样库生成带人性化处理的 MIDI 鼓轨与节奏声部
- 在 REAPER 内的 Daemon Console 面板做参考曲对比与混音诊断

## 场景标签

 · 领域:音频制作/DAW 自动化

## 证据(README 行号)

> L7: Reaper Daemon is a REAPER MCP server and file bridge for driving REAPER from
> L14: files, and an optional stdio MCP server, `reaper_mcp.py`, exposes the same

## 星数曲线

```mermaid
xychart-beta
    title "wretcher207/reaper-daemon 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 36 --> 53
    line [37, 38, 39, 40, 42, 44, 46, 47, 48, 50, 51, 52]
```

2026-11-22 37 → 2026-12-21 52（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3a69086267a6` · [字段定义](../../DATASET.md)*
