# pulseaiclub/phi

⭐ 1,017 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://usephiagent.com) · 组织维护

**终端中的轻量 AI 编码 agent，TUI 界面直连主流 LLM**

用 Go 编写的终端编码 agent，以 TUI 形式提供：模型通过 read/write/edit/bash/grep/find/ls 等工具读写代码与执行命令；支持 sub-agents、渐进式 MCP 服务器管理、SKILL.md 技能文件、扩展插件、会话持久化与分叉、内建 git diff 全屏审查与源码查看器。通过安装脚本分发约 15 MB 的单二进制（无 Node/Python 运行时），配置走 ~/.phi/config.yaml 或环境变量，路由字段指定 OpenAI/Anthropic/Gemini 三种 API 协议。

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

- TUI 内提供模型可调用的 read/write/edit/bash 等工具集
- sub-agents 任务、MCP 服务器管理与扩展插件机制
- 内建 /diff 全屏 git 审查，可逐行留注并交给 agent 处理
- 单二进制约 15 MB，仅依赖系统库（无 Node/Electron/Python）

## 适用场景

- 在终端里用自然语言驱动的 agent 修改和审查代码
- 为不同任务角色配置不同模型并分叉管理会话
- 通过 MCP 接入外部工具扩展 agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L83: The TUI gives the model four core tools — `read`, `write`, `edit`, and
> L168: Provider routing uses the explicit `api` field (`OpenAI` / `Anthropic` /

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f0ec2b7de04a` · [字段定义](../../DATASET.md)*
