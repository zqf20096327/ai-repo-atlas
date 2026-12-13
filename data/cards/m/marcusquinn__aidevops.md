# marcusquinn/aidevops

⭐ 484 · Shell · MIT · 推送 2026-12-12 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向开发者的 AI DevOps 插件框架：从意图到验证交付**

aidevops.sh 是 OpenCode 的插件与 AI DevOps 框架，提供 17 个主 agent、2,250+ 子 agent、110+ slash 命令与 2,210+ 辅助脚本，把软件、基础设施、业务等任务从意图推进到经过验证的交付。机制上按需加载上下文、按工作负载分级路由模型、隔离工作并用证据门控危险操作，密钥不入聊天与 Git。通过 Homebrew 或 npm 安装，默认运行时为 OpenCode，也支持 Claude Code 与 Codex CLI。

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

- 17 个主 agent、2,250+ 子 agent、110+ slash 命令的结构化 agent 体系
- 模型按 simple/standard/thinking 工作负载分级路由，provider 中立
- Pulse 每 2 分钟调度无头 worker，自动认领 auto-dispatch 标签的 issue
- 凭据池按 provider 多账号轮换以应对速率限制

## 适用场景

- 用一条对话驱动项目从计划到 PR 合并的完整交付流程
- 为多个仓库开启无人值守的自治工作与例行任务
- 统一管理模型账号凭据与密钥，避免令牌进入聊天记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L203: - **Recommended runtime:** OpenCode; Claude Code and Codex CLI are supported interactive runtimes

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 18 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 453 --> 486
    line [455, 456, 467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484]
```

2026-11-14 455 → 2026-12-13 484（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d52782f04e6b` · [字段定义](../../DATASET.md)*
