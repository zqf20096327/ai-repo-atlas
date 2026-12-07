# cxlinux-ai/cx-core

⭐ 86 · Makefile · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/cxlinux-ai/cx-core) · [官网](https://cxlinux.ai/) · 组织维护

**AI-native Linux 终端：自然语言完成 Ubuntu/Debian 系统管理**

CX Linux 提供 cx-terminal 智能终端与 CLI，让 Ubuntu/Debian 用户以自然语言执行系统管理：cx ask 生成命令预览并经 [y/N] 确认后执行，cx install/what/fix/explain 覆盖软件安装、系统查询、错误修复与概念解释，另有 apt/pip 依赖冲突预测模块。AI 支持本地模型（约 5GB，离线）、Claude API 或 Ollama 三种后端。架构上为基于 WezTerm 的 GPU 加速终端加 Rust 编写的 LLM 编排引擎与特权操作守护进程。APT 包要求 Ubuntu 24.04+/glibc 2.39，其他平台需源码构建；BSL 1.1 许可，2032 年转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- cx ask 自然语言生成命令，预览并确认后才执行，默认空输入视为拒绝
- 本地模型（约 5GB）离线回答，失败时可回退 Claude API 或 Ollama
- cx install/what/fix/explain 与依赖冲突预测模块
- 守护进程 + Unix socket JSON-RPC 架构执行特权系统任务

## 适用场景

- 用自然语言在 Ubuntu 上安装软件包或查询磁盘占用
- 让 AI 预览并确认修复系统错误的命令
- 离线服务器上用本地模型完成日常运维问答

## 场景标签

 · 领域:系统管理/DevOps

## 证据(README 行号)

> L44: CX Linux is an AI-native operating system that simplifies system administration through natural language. It provid
> L76: |`cx ask`|Ask in natural language; shows the suggested commands (add `-d` to run AI suggestions after a `[y/N]` con
> L121: - **Local-first AI**: with the downloaded model, questions are answered on your machine. Add `--local` to guarante

## 星数曲线

```mermaid
xychart-beta
    title "cxlinux-ai/cx-core 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-07"]
    y-axis "stars" 81 --> 87
    line [82, 83, 84, 85, 86, 86]
```

2026-11-26 82 → 2026-12-07 86（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b17eb08a1465` · [字段定义](../../DATASET.md)*
