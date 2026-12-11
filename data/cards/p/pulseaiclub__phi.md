# pulseaiclub/phi

⭐ 1,016 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://pulseaiclub.github.io/) · 组织维护 · 中文 README

**终端里的 AI 编码 agent：TUI 对话改码、子 agent、MCP 与 diff 审查**

用 Go 编写的终端 AI 编码 agent，以 TUI 提供对话式编码：模型通过 read/write/edit/bash/grep 等工具读写代码；支持子 agent 任务、锚定式 sloppy edits、渐进式 MCP 接入、PXB 扩展系统与 SKILL.md 技能文件。内置全屏 git diff 审查（可留行内备注交回 agent）、源码/Mermaid 查看器、分支切换、会话持久化与 fork/compact。配置走 ~/.phi/config.yaml 与环境变量，按 api 字段路由 OpenAI/Anthropic/Gemini。二进制约 15 MB，无 Node/Python 运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 中模型使用 read/write/edit/bash/grep 等工具完成编码请求
- 子 agent 任务、MCP 服务器管理与 PXB 扩展系统
- 内置 /diff 全屏 git 审查，可加行内备注交回 agent
- 会话按目录持久化为 JSONL，支持 fork 与上下文压缩

## 适用场景

- 在终端里用对话方式让 agent 修改本地代码
- 审查 agent 产生的 diff 并逐行留备注后再让模型修改
- 以 headless 模式跑单次 agent 循环（phi run -p）
- 通过 MCP 与扩展扩展 agent 的外部能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L83: The TUI gives the model four core tools — `read`, `write`, `edit`, and
> L280: |`phi run -p "…"`|Run one agent loop headlessly (see below)|

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 14 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 1002 --> 1017
    line [1003, 1004, 1005, 1007, 1008, 1010, 1013, 1011, 1012, 1013, 1014, 1015, 1016, 1016]
```

2026-11-12 1,003 → 2026-12-11 1,016（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `2f3babacb170` · [字段定义](../../DATASET.md)*
