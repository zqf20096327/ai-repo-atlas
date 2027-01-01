# Apartman36/skydesk

⭐ 5 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Apartman36/skydesk) · [官网](https://apartman36.github.io/sarychev-web/en/work/skydesk/) · 个人维护

**让 AI agent 通过 MCP/CLI 控制 Windows 桌面的 222KB 驱动**

SkyDesk 以 PyPI 包与 MCP 服务器形式提供 Windows 桌面控制能力：截图、点击、输入、滚动、剪贴板等 7-14 个工具，default 档约 1,249 token 上下文，面向 4B-35B 本地 VLM 与编码 agent。支持本机运行或经 OpenSSH 从 macOS/Linux 控制远程 Windows（绕过 Session 0），可并行驱动多机 fleet。内置 Fluent 2 托盘 GUI、鼠标移动接管与 Watch-Only/Stop 安全开关，零第三方 pip 依赖，首次调用自动编译 C# 监听器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 双档 profile：default 7 工具 ~1,249 tok / full 14 工具 ~4,228 tok
- OpenSSH 远程控制绕过 Session 0，支持并行 fleet 与 per-target FIFO 锁
- 面向 4B-35B 本地 VLM 的紧凑 e1..eN 行输出与 fail-closed 非可编辑元素守卫
- 鼠标移动超 40px 接管、Ctrl+Alt+Pause 中断、托盘 Watch-Only/Stop 安全机制

## 适用场景

- 让 Claude Code/Codex/Cursor 等 agent 操作本地 Windows 桌面完成 GUI 任务
- 从 macOS/Linux 经 SSH 批量控制多台 Windows 机器
- 在消费级 GPU 上跑小型本地 VLM 做 computer-use 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  Native Windows computer use for Claude Code, Codex, Cursor, LM Studio, and Antigravity.
> L20: Requires Python 3.11+ (`0` third-party pip dependencies). `--auto-init` builds and starts the `222 KB` native Windo
> L46: - **Remote OpenSSH (bypasses Session 0):** run `uvx skydesk init` once, then omit `--local --auto-init` in your MCP

## 星数曲线

```mermaid
xychart-beta
    title "Apartman36/skydesk 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b182074a1002` · [字段定义](../../DATASET.md)*
