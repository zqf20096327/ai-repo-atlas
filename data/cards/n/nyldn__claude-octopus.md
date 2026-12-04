# nyldn/claude-octopus

⭐ 4,533 · Shell · MIT · 推送 2026-12-03 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**给 Claude Code 用户在同一任务上获取多模型意见的插件**

以 Claude Code 插件形式运行的多模型工作流编排工具：在内置 Claude Code 之外接入十二个外部提供方（Codex、Copilot、Qwen、Ollama、OpenRouter 等），通过 /octo:* 命令显式触发升级路径，用 75% 共识门在发布前标记模型间分歧。默认休眠，不拦截普通提示。提供 31 个角色 persona、56 个命令、64 个技能模块，支持会话间持久记忆与自主执行全流程的 Dark Factory 模式。要求 Claude Code v2.1.14+，支持 Linux/macOS，Windows 需经 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入十二个外部提供方，每个提供方检测到即可用
- 75% 共识门在多模型意见分歧时标记
- 31 persona / 56 命令 / 64 技能的显式调用体系
- 支持 Claude Code、Codex CLI、Cursor（MCP）、OpenCode、Factory Droid 多宿主安装

## 适用场景

- 在代码合入前用多个模型做对抗式审查
- 研究或设计任务需要多模型意见交叉验证
- 已有多种 AI 订阅或本地模型想统一编排使用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L17: 🐙 **Research, build, review, and ship — with twelve external providers checking the host's work.** Claude-native ha

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 4277 --> 4556
    line [4346, 4350, 4300, 4413, 4429, 4433, 4436, 4441, 4442, 4445, 4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533]
```

2026-11-01 4,346 → 2026-12-04 4,533（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f7ad80e22926` · [字段定义](../../DATASET.md)*
