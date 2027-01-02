# dragonked2/alphacode

⭐ 810 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的开源 AI 编程 agent，免费起步、可切换 54+ 模型供应商**

Rust 编写的终端 AI 编程 agent：读取代码库、规划任务、编辑文件、运行命令与测试、驱动真实 Firefox 会话、控制桌面应用，并以测试和 diff 自证结果。内置 AlphaCloud 免费模型层，安装后无需 API key 即可启动；也可通过 /model 切换到 54+ 供应商或本地模型。提供 Swarm 多 agent 并行、40+ 内置工具、会话持久化恢复，以及 Skills、MCP、hooks 扩展机制。MIT 许可，支持 Windows/macOS/Linux，另有桌面/Web GUI（--gui）与 JSON/NDJSON 脚本化输出模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AlphaCloud 免费模型层，启动无需 API key
- 40+ agent 工具，覆盖文件、shell、web、浏览器与桌面自动化
- Swarm 模式将大目标拆分给并行 agent
- 会话持久化，可在重启/崩溃/SSH 断开后恢复

## 适用场景

- 不办账号不绑卡，免费体验终端 AI 编程 agent
- 让 agent 修复失败测试并运行测试验证结果
- 通过 Firefox 自动化批量操作网页
- 多 agent 并行拆解大型重构任务

## 场景标签

`编码 Agent` `多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A free Claude Code alternative built in Rust.** AlphaCode reads your codebase, edits files, runs commands and test
> L148: It is an open-source alternative to terminal coding agents such as **Claude Code, Codex CLI, Aider, OpenCode, Gemi

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 721 --> 812
    line [728, 735, 746, 753, 752, 760, 761, 760, 762, 763, 766, 772, 780, 782, 787, 795, 797, 799, 800, 802, 803, 805, 805]
```

2026-12-04 728 → 2027-01-02 805（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `876a5b2c29f5` · [字段定义](../../DATASET.md)*
