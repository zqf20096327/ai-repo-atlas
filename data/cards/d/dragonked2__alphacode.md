# dragonked2/alphacode

⭐ 772 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**开源终端 AI 编程 agent，Rust 编写，可接 54+ 模型**

AlphaCode 是运行在终端里的开源 AI 编程 agent，以 Rust 实现，MIT 许可。它读取仓库、规划任务、编辑文件、运行命令与测试，并通过权限提示让用户确认高风险操作；工作流为理解—规划—执行—观察—验证—报告的循环。除文件与 shell 外还支持驱动真实 Firefox 会话和桌面应用，提供 Swarm 多 agent 并行模式、会话可恢复机制、Skills/MCP/hooks 扩展。安装脚本覆盖 macOS/Linux/Windows，二进制约 28 MB 内存占用（自述基准）。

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

- 40+ 内置 agent 工具（文件、shell、web、UI 操作）
- 54+ 提供商接入或本地模型，兼容 OpenAI-compatible 端点
- Swarm 模式将大目标拆分给并行 agent
- 会话持久化，可在重启、崩溃、SSH 断连后恢复

## 适用场景

- 在终端中让 agent 自动修 bug 并运行测试验证
- 让 agent 阅读并讲解陌生代码库结构
- 通过 Firefox 自动化测试网页表单
- 用 Swarm 并行做多视角架构/安全/性能审查

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: # AlphaCode: Open-Source AI Coding Agent for Your Terminal
> L9: **Connect any of 54+ providers — or run a local model.** Claude, GPT, Gemini, DeepSeek, GitHub Copilot, OpenRouter, 
> L112: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 615 --> 779
    line [628, 629, 631, 635, 640, 658, 674, 678, 682, 686, 691, 705, 709, 715, 728, 735, 746, 753, 752, 760, 761, 760, 762, 763, 766]
```

2026-11-18 628 → 2026-12-17 766（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9547a4df05e4` · [字段定义](../../DATASET.md)*
