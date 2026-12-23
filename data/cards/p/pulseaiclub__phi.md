# pulseaiclub/phi

⭐ 1,075 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://usephiagent.com) · 个人维护 · 中文 README

**终端里的轻量 AI 编程 agent，含子 agent 与 MCP**

用 Go 编写的终端 AI 编程 agent，单个约 15 MB 静态二进制，仅依赖系统库（不含 Node/Electron/Python）。提供 TUI 交互模式与 `phi run` 无头模式，内置 read/write/edit/bash/grep 等小型工具集，支持子 agent（explore/review/worker，转录不进入父上下文）、MCP 服务器、SKILL.md 技能与 Go/Rust/TypeScript 的 PXB 原生扩展，并可通过安装脚本或源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 15 MB 静态二进制，仅依赖系统库
- 子 agent 隔离运行，转录不进入父上下文
- MCP 服务器按需加载 schema，配置多个时 token 开销约 0
- /diff 与 /code 提供终端内 git 审查与源码查看

## 适用场景

- 在终端中让 AI agent 直接读写和编辑代码
- 派发隔离的 explore/review/worker 子任务
- 用无头模式把 agent 接入脚本化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L63: - **Small and fast** — a ~15 MB static binary, ~31 ms to first frame, system

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 949 --> 1086
    line [1010, 1013, 1011, 1012, 1013, 1014, 1015, 1016, 1017, 1018, 960, 1007, 1046, 1062, 1039, 1067, 1075, 1075]
```

2026-11-24 1,010 → 2026-12-23 1,075（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `552a23ca32c6` · [字段定义](../../DATASET.md)*
