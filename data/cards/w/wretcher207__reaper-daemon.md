# wretcher207/reaper-daemon

⭐ 42 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/wretcher207/reaper-daemon) · [官网](https://www.deadpixeldesign.com/workflows/reaper-daemon/) · 个人维护

**让 AI 代理通过 MCP 操控 REAPER 完成混音的桥接服务器**

面向 REAPER DAW 的 MCP 服务器与文件桥：AI 代理（Claude Code、Codex、Cursor 等可读写文件的客户端）将 JSON 命令文件放入指定文件夹，REAPER 内的 Lua 脚本执行并回写结果；另提供可选 stdio MCP 服务器供 Claude Desktop 使用。可读取全部插件与参数、设置 FX 值、写自动化，并通过渲染前后对比测量混音动作的效果。所有变更位于 REAPER 撤销块内。纯 Lua 加 Python 3.10+，核心无 pip 依赖，渲染与音频采集默认关闭。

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

- JSON 文件桥协议：无网络套接字、无端口、无扩展
- scan_fx 读取全部插件参数，verify_change 测量混音前后音频变化
- 打包为 Claude 插件，含 7 个技能（编曲、鼓编程、人化、吉他贝斯等）
- CLI、MCP 服务器、REAPER 内置聊天控制台三种接入方式

## 适用场景

- 让 Claude 代理根据自然语言指令调整混音参数
- 对混音动作做前后音频测量验证
- 用 AI 生成鼓 MIDI、吉他贝斯段落等编曲内容
- 在 REAPER 内通过聊天面板让代理操作工程

## 场景标签

 · 领域:音频工程/AI 工具链

## 证据(README 行号)

> L7: Reaper Daemon is a REAPER MCP server and file bridge for driving REAPER from
> L14: files, and an optional stdio MCP server, `reaper_mcp.py`, exposes the same

## 星数曲线

```mermaid
xychart-beta
    title "wretcher207/reaper-daemon 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 17 --> 44
    line [19, 29, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 42, 42]
```

2026-11-07 19 → 2026-12-07 42（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cdf5c420b7ba` · [字段定义](../../DATASET.md)*
