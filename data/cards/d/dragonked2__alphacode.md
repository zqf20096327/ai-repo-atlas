# dragonked2/alphacode

⭐ 802 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端 AI 编程 agent：读代码、改文件、跑测试并自验证**

Rust 编写的终端 AI 编程 agent，内置免费 AlphaCloud 模型层，无需 API key 即可启动。它读取代码库、规划任务、编辑文件、运行命令与测试、驱动 Firefox 会话与桌面应用，并以测试和 diff 复核自身产出；支持 Swarm 多 agent 并行、会话断点恢复、Skills/MCP/hooks 扩展。默认走 AlphaCloud，可通过 /model 切换到 54+ 提供商或本地模型。提供 macOS/Linux/Windows 一行式安装脚本，GUI 需浏览器或原生窗口，README 提示 AlphaCloud 免费层的可用性与用量限制可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 内置 agent 工具（文件、shell、web、浏览器、桌面自动化）
- 54+ 模型提供商，含 Ollama/LM Studio 本地模型与 OpenAI 兼容端点
- Swarm 模式将大目标拆分给并行 agent
- 会话持久化，可在重启、崩溃、SSH 断连后恢复

## 适用场景

- 免费试用终端 AI 编程助手，无需注册与 API key
- 让 agent 定位并修复 bug、运行测试并复核 diff
- 自动化 Firefox 网页操作或桌面应用控制
- CI/脚本中以 JSON 输出模式批量运行任务

## 场景标签

`编码 Agent` `多智能体` `GUI 自动化` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A free Claude Code alternative built in Rust.** AlphaCode reads your codebase, edits files, runs commands and test
> L144: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s
> L148: It is an open-source alternative to terminal coding agents such as **Claude Code, Codex CLI, Aider, OpenCode, Gemi

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 675 --> 813
    line [686, 691, 705, 709, 715, 728, 735, 746, 753, 752, 760, 761, 760, 762, 763, 766, 772, 780, 782, 787, 795, 797, 799, 800, 802]
```

2026-11-28 686 → 2026-12-27 802（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a33f09636ec5` · [字段定义](../../DATASET.md)*
