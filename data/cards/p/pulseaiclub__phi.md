# pulseaiclub/phi

⭐ 1,079 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://usephiagent.com) · 组织维护 · 中文 README

**终端里的高性能 AI 编码 agent，含子代理与 MCP**

用 Go 编写的终端 TUI 编码 agent，以约 15 MB 静态二进制发布，仅依赖系统库（无 Node/Electron/Python）。内置精简工具集（read/write/edit/bash/grep/find/ls），支持 MCP 服务器以 mcp:// URL 挂载并在调用前不占用 schema token，支持隔离的 explore/review/worker 子代理、SKILL.md 技能、/diff 行内 git 评审与 /code 源码查看。配置通过 phi config 或环境变量指定模型与 API key，另提供 headless 的 phi run 模式。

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

- 约 15 MB 静态二进制，约 31 ms 首帧，仅依赖系统库
- MCP 服务器按需调用，未调用时几乎不占 schema token
- 隔离子代理（explore/review/worker），转录不进入父上下文
- 支持 SKILL.md 技能与 headless 的 phi run 模式

## 适用场景

- 在终端里让 agent 读写和编辑代码文件
- 通过 /diff 做带行内备注的 git 代码评审
- 以环境变量指定模型后快速启动 TUI 会话
- 用 headless 模式在脚本/流水线中运行 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L63: - **Small and fast** — a ~15 MB static binary, ~31 ms to first frame, system
> L66: - **A tiny toolset** — `read`, `write`, `edit`, `bash`, `grep`, `find`, `ls`.

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 949 --> 1089
    line [1014, 1015, 1016, 1017, 1018, 960, 1007, 1046, 1062, 1039, 1067, 1075, 1074, 1075, 1077, 1078, 1078]
```

2026-12-03 1,014 → 2027-01-02 1,078（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ab5500a9c8c4` · [字段定义](../../DATASET.md)*
