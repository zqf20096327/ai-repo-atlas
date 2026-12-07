# pulseaiclub/phi

⭐ 1,015 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://pulseaiclub.github.io/) · 组织维护 · 中文 README

**终端里的轻量 AI 编码 Agent：TUI/无头两种模式改代码**

基于 Go 的终端 AI 编码 Agent，二进制约 15 MB，提供交互 TUI 与 `phi run` 无头模式。模型通过 read/write/edit/bash/grep 等工具读写仓库完成任务；支持 sub-agents、SKILL.md 技能、MCP 服务器管理、扩展插件、会话持久化与 fork、内嵌 git diff 审查与源码查看器。配置走 `~/.phi/config.yaml` 与环境变量，按 OpenAI/Anthropic/Gemini 显式路由。macOS/Linux 提供安装脚本，Windows 提供 PowerShell 脚本，也可从源码构建（Go 1.26.3+）。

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

- TUI 与无头（`phi run -p`）两种运行模式，支持 JSONL 事件输出
- 四核心工具（read/write/edit/bash）+ grep/find/ls，渐进式 MCP 接入
- 内嵌 /diff git 审查、/code 源码查看器与 /branch 分支切换
- 会话按工作目录持久化为 JSONL，支持 fork/compact/续跑

## 适用场景

- 在终端里让 agent 修复失败的测试或完成改动
- 用无头模式把 agent 循环接进脚本或流水线
- 在 diff 审查里给 agent 留行级备注后交回处理
- 按项目目录管理多份可续跑的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L276: |`phi run -p "…"`|Run one agent loop headlessly (see below)|
> L85: The TUI gives the model four core tools — `read`, `write`, `edit`, and

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 597 --> 1053
    line [635, 951, 1002, 1003, 1004, 1005, 1007, 1008, 1010, 1013, 1011, 1012, 1013, 1014, 1015, 1015]
```

2026-11-07 635 → 2026-12-07 1,015（+380）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `31d5bb1e8e3b` · [字段定义](../../DATASET.md)*
