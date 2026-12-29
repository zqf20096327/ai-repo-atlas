# BA-CalderonMorales/terminal-jarvis

⭐ 138 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/BA-CalderonMorales/terminal-jarvis) · [官网](https://terminal-jarvis.com) · 个人维护

**多 AI 编码 CLI 的统一终端切换器与就绪检查面板**

用 Rust 编写的终端命令中心，用于在 Codex、Claude Code、OpenCode 等编码 agent CLI 之间切换。提供交互式 TUI 切换器（fleet picker、readiness dashboard、命令预览）与 headless 命令两类界面，覆盖 25 个 agent 描述符与 9 种能力，可查看二进制与环境就绪状态、安装/升级 harness、预览确切 shell 命令后执行，并提供可选的本地安全门与 Trivy 扫描。通过 Cargo、npm、Homebrew 分发，也可 npx 免安装直接运行。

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

- 交互式 TUI 与 headless 命令双模式，25 个编码 agent 目录
- check 命令报告二进制与环境就绪状态，plan 预览确切 shell 命令
- 可选本地安全门与 Trivy 扫描
- Cargo/npm/Homebrew 三渠道分发，npx 免安装可用

## 适用场景

- 在多个 AI 编码 CLI 之间快速切换当前活跃 harness
- 启动前检查各 agent 二进制与凭据是否就绪
- 脚本或 CI 中以 headless 方式调用编码 agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Command center for orchestrating context switching between coding-agent harnesses**
> L5: > **Safe Testing Recommended**: Terminal Jarvis is a harness for AI coding tools
> L42: Inspect and safely gate catalog descriptors for Claude, Gemini, Qwen, Pi, Droid and a variety of other AI assistant

## 星数曲线

```mermaid
xychart-beta
    title "BA-CalderonMorales/terminal-jarvis 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-16", "2026-12-29"]
    y-axis "stars" 137 --> 140
    line [138, 139, 138, 138]
```

2026-11-30 138 → 2026-12-29 138（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0fe77d84b3fa` · [字段定义](../../DATASET.md)*
