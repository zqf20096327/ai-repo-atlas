# pulseaiclub/phi

⭐ 1,018 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://usephiagent.com) · 组织维护 · 中文 README

**终端里的轻量 AI 编码 agent，提供 TUI、子 agent 与 MCP 管理**

用 Go 编写的终端 AI 编码 agent：通过 TUI 与模型对话，模型可调用 read/write/edit/bash/grep 等工具完成编码任务；支持子 agent、会话持久化（JSONL）、/diff 全屏 git 审查并向 agent 提交行注、/code 源码与 Mermaid 查看、分支切换、headless 单轮运行（phi run）、技能（SKILL.md）与扩展插件体系、MCP 服务器管理。模型通过 config.yaml 或环境变量配置，按 api 字段路由到 OpenAI/Anthropic/Gemini。提供安装脚本与源码构建（Go 1.26.3+）两种途径。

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

- 模型可调用 read/write/edit/bash/grep/find/ls 工具执行编码任务
- /diff 全屏 git 审查，可将行注交给 agent 处理
- 会话按工作目录持久化为 JSONL，支持 fork/compact
- 子 agent、SKILL.md 技能与 PXB 扩展插件体系

## 适用场景

- 在终端中让 AI agent 直接读写和修改代码
- 审查 git 变更并把行级注解交给 agent 修改
- 无头模式下批量运行单轮编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L83: The TUI gives the model four core tools — `read`, `write`, `edit`, and
> L19: - 15 MB · ~31 ms · sub-agents · anchored sloppy edits · progressive MCP · PXB extensions · native diff review & cod

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 14 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 1004 --> 1019
    line [1005, 1007, 1008, 1010, 1013, 1011, 1012, 1013, 1014, 1015, 1016, 1017, 1018, 1018]
```

2026-11-16 1,005 → 2026-12-15 1,018（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `45ffd2cb491c` · [字段定义](../../DATASET.md)*
