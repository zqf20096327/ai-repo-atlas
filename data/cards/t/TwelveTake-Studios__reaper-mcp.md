# TwelveTake-Studios/reaper-mcp

⭐ 131 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/TwelveTake-Studios/reaper-mcp) · [官网](https://twelvetake.com) · 组织维护

**让 AI 助手通过 MCP 控制音乐软件 REAPER 的服务器**

以 Model Context Protocol 服务器形式发布的工具，通过运行在 REAPER 内的 Lua 桥接脚本与 JSFX 插件，让 MCP 兼容的 AI 助手对 REAPER 执行混音、母带、MIDI 作曲与音乐生产操作。提供 191 个工具，含侧链压缩、母带链、并行压缩等多步工作流一键调用；通信基于文件交换，无需网络配置；所有修改进入 REAPER 撤销历史，可按文件夹与工具名限制助手权限。需 Python 3.10+ 与 MCP 兼容客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 191 个工具：FX 参数、路由、自动化包络、MIDI 编辑、响度/真峰测量等
- 侧链压缩、母带链、并行压缩等多步任务单次调用完成
- 基于文件信箱通信，零网络配置；每次 AI 修改计入 REAPER 撤销历史
- 支持 REAPER_MCP_ALLOWED_PATHS 与禁用工具列表限制助手访问范围

## 适用场景

- 用对话方式让 AI 助手完成 REAPER 内的混音与路由设置
- 为母带处理自动搭建效果链并测量响度指标
- 让 AI 助手批量编辑 MIDI 音符、量化、人性化处理
- 限制 AI 助手只能访问指定文件夹内的工程项目

## 场景标签

 · 领域:音乐制作/AI 工具链

## 证据(README 行号)

> L13: TwelveTake REAPER MCP is a Model Context Protocol server that enables AI assistants to control REAPER for mixing, m
> L61: - An MCP-compatible AI assistant

## 星数曲线

```mermaid
xychart-beta
    title "TwelveTake-Studios/reaper-mcp 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 105 --> 133
    line [107, 109, 110, 114, 115, 116, 117, 119, 120, 123, 125, 126, 127, 129, 131, 131]
```

2026-11-12 107 → 2026-12-11 131（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `62ce8dd59f9c` · [字段定义](../../DATASET.md)*
