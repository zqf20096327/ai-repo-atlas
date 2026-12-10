# pulseaiclub/phi

⭐ 1,016 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://pulseaiclub.github.io/) · 组织维护 · 中文 README

**终端里的轻量 AI 编码 agent（TUI，Go 实现）**

用 Go 编写的终端 AI 编码 agent，二进制约 15 MB，提供 TUI 交互界面与 headless 单轮运行（`phi run -p`）。TUI 内模型通过 read/write/edit/bash/grep/find/ls 工具完成编码任务；支持 sub-agents、anchored sloppy edits、渐进式 MCP、PXB 扩展、会话持久化与 fork、`/diff` 全屏 git 审查、代码/Mermaid 查看器与分支切换。通过 `~/.phi/config.yaml` 或环境变量配置模型，路由到 OpenAI/Anthropic/Gemini。安装用官方脚本或从源码构建（Go 1.26.3+）。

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

- TUI 提供 read/write/edit/bash 等核心工具供模型操作代码
- sub-agents、MCP、SKILL.md 技能与 PXB 扩展机制
- /diff 全屏 git 审查可添加行注并交回 agent
- 会话按目录持久化为 JSONL，支持 fork 与 /compact 压缩

## 适用场景

- 在终端里让 agent 直接读写和修改项目代码
- 对 agent 产生的改动做 git diff 审查并反馈行注
- headless 运行单轮 agent 任务做自动化编码
- 管理 MCP 服务器与扩展的终端工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L19: - 15 MB · ~31 ms · sub-agents · anchored sloppy edits · progressive MCP · PXB extensions · native diff review & cod
> L85: The TUI gives the model four core tools — `read`, `write`, `edit`, and

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 15 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 1001 --> 1017
    line [1002, 1003, 1004, 1005, 1007, 1008, 1010, 1013, 1011, 1012, 1013, 1014, 1015, 1016, 1016]
```

2026-11-11 1,002 → 2026-12-10 1,016（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `07d788a60334` · [字段定义](../../DATASET.md)*
