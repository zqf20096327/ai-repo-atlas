# pulseaiclub/phi

⭐ 1,016 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://usephiagent.com) · 组织维护

**终端里的 AI 编程 agent：TUI 对话驱动读写编辑代码**

用 Go 编写的终端 AI 编程 agent，提供 TUI 交互界面与 headless 的 `phi run -p` 单轮执行。模型通过 read/write/edit/bash/grep/find/ls 等工具完成代码任务，支持 sub-agents、SKILL.md 技能、渐进式 MCP 服务器管理与 PXB 扩展。内置 `/diff` 全屏 git 审查（可留行注记交给 agent）、`/code` 源码与 Mermaid 查看器、分支切换、会话持久化与 `/compact` 上下文压缩。安装脚本覆盖 macOS/Linux/Windows，亦可 Go 源码构建；首启需配置模型与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 四核心工具 read/write/edit/bash 加 grep/find/ls，模型自主完成代码任务
- sub-agents、SKILL.md 技能、MCP 服务器管理与扩展机制
- 内置 /diff git 审查、/code 源码/Mermaid 查看器与分支切换
- 会话按工作目录持久化为 JSONL，支持 fork 与上下文压缩

## 适用场景

- 在终端里用自然语言让 agent 修改和审查代码
- 配置 MCP 服务器扩展 agent 的工具能力
- 用 headless 模式跑单轮自动化代码任务
- 多语言开发者的本地会话管理与 git diff 审查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L83: The TUI gives the model four core tools — `read`, `write`, `edit`, and

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 1003 --> 1017
    line [1004, 1005, 1007, 1008, 1010, 1013, 1011, 1012, 1013, 1014, 1015, 1016, 1016]
```

2026-11-13 1,004 → 2026-12-12 1,016（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `bdbfcd93b849` · [字段定义](../../DATASET.md)*
