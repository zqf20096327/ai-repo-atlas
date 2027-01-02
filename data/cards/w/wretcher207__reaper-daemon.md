# wretcher207/reaper-daemon

⭐ 64 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/wretcher207/reaper-daemon) · [官网](https://www.deadpixeldesign.com/workflows/reaper-daemon/) · 个人维护

**让 AI agent 通过 MCP/文件桥驱动 REAPER 混音的 Lua+Python 工具**

REAPER 的 MCP server 与文件桥：agent 在文件夹中写入 JSON 命令文件，REAPER 内的 Lua 脚本执行并写回 JSON 结果，无需网络端口或 REAPER 扩展。支持读取全部插件与参数、以真实单位设置 FX、写自动化、前后音频测量验证（verify_change）、MIDI 与鼓组 DSL、吉他/贝斯 riff 生成。提供 CLI、stdio MCP server 与 Claude plugin（含 7 个技能）三种接入方式。macOS/Windows/Linux，核心桥与 MCP server 无需 pip 包；渲染/采集与测量默认关闭，需显式开启；SWS 扩展仅测量必需。MIT 许可。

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

- JSON 文件桥协议：Lua 脚本在 REAPER 内执行命令并写回结果，无网络端口
- verify_change 采集混音动作前后的音轨并报告音频变化
- Claude plugin 形式捆绑 7 个技能（编曲、鼓编程、人声化等）
- 所有操作位于 REAPER undo block，Ctrl+Z 可回退 agent 的改动

## 适用场景

- 用 Claude 或其他 MCP 客户端对打开的 REAPER 工程做混音调整
- 用自然语言查询工程中插件及其参数设置
- 从音频转写鼓 MIDI 或生成吉他/贝斯/键盘声部
- 测量响度、频谱与动态以验证混音改动效果

## 场景标签

 · 领域:音频工程/音乐制作工具

## 证据(README 行号)

> L7: Reaper Daemon is a REAPER MCP server and file bridge for driving REAPER from
> L11: The agent drops a JSON command file in a folder. A Lua script inside REAPER
> L14: files, and an optional stdio MCP server, `reaper_mcp.py`, exposes the same

## 星数曲线

```mermaid
xychart-beta
    title "wretcher207/reaper-daemon 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 66
    line [38, 39, 40, 42, 44, 46, 47, 48, 50, 51, 52, 54, 55, 56, 58, 59, 63, 64, 64]
```

2026-12-03 38 → 2027-01-02 64（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7d343d0b255f` · [字段定义](../../DATASET.md)*
