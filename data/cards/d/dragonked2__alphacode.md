# dragonked2/alphacode

⭐ 752 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的免费开源 AI 编码 agent，无需 API key 即可启动**

Rust 编写的终端 AI 编码 agent，可读取仓库、规划任务、编辑文件、运行命令与测试、搜索网页、驱动 Firefox 会话及控制桌面应用，并以测试和 diff 审查验证自身工作。内置免费模型可免 API key 使用，也可接入 Claude、GPT、Gemini、DeepSeek、Ollama 等 OpenAI 兼容端点。核心机制为 understand-plan-execute-observe-verify 循环，支持 Swarm 多 agent 并行、会话持久化恢复、权限提示与 MCP/技能扩展。提供 macOS/Linux/Windows 一键安装脚本与原生 GUI 工作台，单会话内存约 28 MB。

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

- 内置免费模型，无需 API key 与注册即可开始
- 40+ 内置 agent 工具，覆盖文件、shell、网页、Firefox 与桌面 UI 操作
- Swarm 模式将大目标拆分给并行 agent
- 会话持久化，可在重启、崩溃或 SSH 断开后恢复

## 适用场景

- 让 agent 定位并修复 bug，同时补充回归测试并运行测试套件
- 理解陌生代码库的结构与入口流程
- 在 Firefox 中自动化测试 Web 应用的表单与页面
- 用 /swarm 从架构、安全、测试、性能多角度并行分析应用

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L112: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s
> L116: It is an open-source alternative to terminal coding agents such as Claude Code, Codex CLI, Aider, and OpenCode, wi

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 553 --> 771
    line [571, 582, 587, 600, 610, 618, 623, 626, 628, 629, 631, 635, 640, 658, 674, 678, 682, 686, 691, 705, 709, 715, 728, 735, 746, 753, 753]
```

2026-11-08 571 → 2026-12-08 753（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1fd0ac214199` · [字段定义](../../DATASET.md)*
