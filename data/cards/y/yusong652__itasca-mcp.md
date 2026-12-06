# yusong652/itasca-mcp

⭐ 243 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/yusong652/itasca-mcp) · [官网](https://pypi.org/project/itasca-mcp/) · 个人维护 · 中文 README

**让 AI agent 通过自然对话运行 ITASCA 岩土仿真软件的 MCP 服务器**

通过 Model Context Protocol 将 AI agent 连接到 PFC、FLAC、3DEC、MPoint、MassFlow 五款 ITASCA 岩土力学仿真引擎，提供 7 个工具：2 个文档浏览/检索工具（命令、Python API、FISH）无需桥接，5 个执行工具（交互 REPL、任务提交、进度监控、中断、历史）需在引擎 Python 内安装 bridge。引擎与 agent 分进程运行，保留引擎 GUI；支持长仿真作为后台任务，bridge 可自升级。要求本地已安装 ITASCA 引擎（订阅版 9.0+ 或指定 6.0/7.0 版本）及任意 MCP 客户端。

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

- 7 个 MCP 工具：文档检索 2 个（无需 bridge）、执行 5 个（交互 REPL/任务/监控/中断/历史）
- 引擎与 agent 分进程，仿真跨会话、跨 agent 可达且保留 GUI
- agent 可读取运行中仿真的中间结果并以后台任务方式跟踪与中断
- 提供各引擎各版本的命令/API/FISH 文档检索，供 agent 写代码前查证

## 适用场景

- 用自然语言对话驱动 PFC/FLAC/3DEC 运行岩土力学仿真
- 让 agent 在仿真运行中读取中间结果并按需调整脚本
- 为仿真引擎文档建立可检索的 agent 知识入口以减少编造命令

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: **itasca-mcp** connects AI agents to ITASCA's geomechanics simulation software — PFC, FLAC, 3DEC, MPoint, and MassF
> L29: - **Multi-client compatible** - works with Claude Code, Codex CLI, Antigravity CLI, GitHub Copilot CLI, OpenCode, t

## 星数曲线

```mermaid
xychart-beta
    title "yusong652/itasca-mcp 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 218 --> 245
    line [220, 227, 228, 229, 230, 231, 232, 233, 234, 235, 238, 239, 240, 242, 243, 243]
```

2026-11-06 220 → 2026-12-06 243（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `780101c742bb` · [字段定义](../../DATASET.md)*
