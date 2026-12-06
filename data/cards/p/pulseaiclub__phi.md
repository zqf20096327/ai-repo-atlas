# pulseaiclub/phi

⭐ 1,015 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://pulseaiclub.github.io/) · 组织维护 · 中文 README

**终端里的轻量 AI 编码 agent：读写改代码、跑 agent 循环**

用 Go 编写的终端编码 agent，提供 TUI 交互与无头两种运行方式。模型通过 read/write/edit/bash/grep 等工具完成代码任务；支持子 agent、锚定 sloppy edits、渐进式 MCP、PXB 扩展、SKILL.md 技能目录与会话持久化（JSONL）。内置 /diff 全屏 git 审查、代码查看器与分支切换。通过 YAML 配置与环境变量接入 OpenAI/Anthropic/Gemini 三类 API 路由。单二进制约 15 MB，从安装脚本或源码（Go 1.26.3+）安装。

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

- TUI 内置 read/write/edit/bash 等核心工具，支持子 agent 与 MCP
- /diff 全屏 git 审查，可向 agent 递交行级批注
- 会话按工作目录持久化为 JSONL，支持 fork/headless 恢复
- 单二进制 ~15 MB，仅链接系统库（无 Node/Python）

## 适用场景

- 在终端里让 agent 修复失败测试或完成代码修改
- 无头模式跑单次 agent 循环并输出 JSONL 事件
- 在 TUI 内审查 diff 并把行级备注交给 agent 处理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L84: The TUI gives the model four core tools — `read`, `write`, `edit`, and
> L322: phi run -p "fix the failing test in internal/tools"

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 15 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-06"]
    y-axis "stars" 597 --> 1053
    line [635, 951, 1002, 1003, 1004, 1005, 1007, 1008, 1010, 1013, 1011, 1012, 1013, 1014, 1015]
```

2026-11-06 635 → 2026-12-06 1,015（+380）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4966fd04aad2` · [字段定义](../../DATASET.md)*
