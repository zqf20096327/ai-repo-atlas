# SunnatbekYusupovTech/sunnatbeeCLI

⭐ 21 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/SunnatbekYusupovTech/sunnatbeeCLI) · [官网](https://github.com/SUNNATBEE/sunnatbeeCLI) · 个人维护

**一键启动 47 个终端 AI CLI 的交互式启动器**

一个基于 bash 的交互式启动器（Aidevix CLI），通过 fzf 菜单以单条命令管理和启动 47 个终端 AI CLI agent（如 Claude Code、Codex、Gemini、Aider 等），面向学生与开发者。机制上提供选中 agent 缺失时自动安装、登录/API key 指引、本地使用统计、--update 批量更新、--doctor 环境检查、agent 定义可经 config 文件扩展。本产品不提供 AI 回答与 API key，被启动的 CLI 为第三方软件，部分需订阅或 API key。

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

- 单命令交互菜单启动 47 个 AI CLI，缺失时自动安装
- 提供 --doctor 环境检查、--update 批量更新与自动升级
- agent 清单存于 config/agents.conf，可配置扩展
- 支持 bash/zsh/cmd/PowerShell，Windows 经 Git Bash 运行

## 适用场景

- 不想记每个 AI CLI 安装命令时统一安装和启动
- 在一台新机器上快速搭建多个终端 AI 编码工具
- 用菜单和统计按使用频率管理和更新已装的 agent

## 场景标签

 · 领域:开发者工具/终端 AI CLI 管理

## 证据(README 行号)

> L40: **Aidevix CLI** — terminaldagi 47 ta top AI CLI agentini (Claude Code, Codex,
> L48: > ⚠️ **Aidevix nima — va nima EMAS.** Aidevix faqat **ishga tushirgich (launcher)**:

## 星数曲线

```mermaid
xychart-beta
    title "SunnatbekYusupovTech/sunnatbeeCLI 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-23 21 → 2026-12-22 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d3c389805fa4` · [字段定义](../../DATASET.md)*
