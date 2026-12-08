# semos-labs/attyx

⭐ 246 · Zig · MIT · 推送 2026-12-05 · [GitHub](https://github.com/semos-labs/attyx) · [官网](https://attyx.sh) · 个人维护

**面向 agent 工作流的 GPU 加速终端，可追踪与驱动 AI agent**

用 Zig 编写的 GPU 加速终端（macOS 用 Metal、Linux 用 OpenGL 渲染），单二进制小于 5MB。面向 AI agent 操作场景：通过 JSON 生命周期钩子或事件总线插件读取 Claude、Codex、opencode 等 agent 的状态并在窗格上以彩色圆点显示；每个窗格有稳定 ID，可经 Unix socket、attyx CLI 与 MCP 桥接让 agent 互相生成窗格、发送按键、读取输出。内置会话、分屏、标签、弹窗、命令面板、22 个主题与 TOML 热重载配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 Claude/Codex/opencode 的 agent 生命周期状态并在窗格显示工作/等待/空闲
- 通过 Unix socket IPC、attyx CLI 与 stdio/HTTP MCP 服务器暴露窗格控制能力
- 内置分屏、守护进程会话、命令面板、22 主题、正则回滚搜索，无需插件
- attyx skill install 一键安装 Claude Code 技能

## 适用场景

- 同时运行多个 coding agent 并一眼看出哪个需要人工介入
- 让一个 agent 通过 MCP 生成、监视并驱动其他 agent
- 作为日常终端用于本地与远程（SSH/Rex）开发会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: **Attyx is a GPU-accelerated terminal built for the agentic era.** It's agent-aware end to end: it tracks agent lif
> L29: The terminal fundamentals — sessions, splits, tabs, popups, a status bar, command palette — are all built in. No tm

## 星数曲线

```mermaid
xychart-beta
    title "semos-labs/attyx 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-21", "2026-11-23", "2026-11-27", "2026-12-07", "2026-12-08"]
    y-axis "stars" 242 --> 247
    line [244, 243, 244, 243, 245, 246, 246]
```

2026-11-08 244 → 2026-12-08 246（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bf93594086df` · [字段定义](../../DATASET.md)*
