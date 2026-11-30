# linuztx/alter-zero

⭐ 184 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**面向开发者的终端 AI 编码 agent，可读写代码并执行命令**

用 Rust 编写的开源终端编码 agent，灵感来自 Claude Code 与 Codex CLI。它直接在项目目录中工作：读取文件、编辑代码、运行命令并检查结果，同时可用于安全研究、技术调查与日常自动化。通过 /login 接入订阅、API 或本地模型服务，支持四种权限模式（manual/edit/auto/master）、审批提示、检查点回滚、子 agent、技能、生命周期钩子与 MCP 服务器，也提供无界面单次回答模式供脚本和 CI 使用。安装方式为 shell 脚本、npm 或源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制，低内存占用，支持持久会话、内联图片与键盘操作
- 支持订阅、API key 及 Ollama/LM Studio 本地模型，并可添加任意 OpenAI 兼容 provider
- 四种权限模式与审批提示、检查点回滚、凭据占位符机制
- 支持子 agent、可复用技能、生命周期钩子与 MCP 服务器扩展

## 适用场景

- 让 agent 定位测试失败原因、修复并运行相关测试
- 审查代码仓库中的安全漏洞并给出修复建议
- 追踪并解释项目中的认证与访问控制实现
- 编写汇总日志并标记重复错误的自动化脚本

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L189: - **Four permission modes.** `manual` asks before file changes and commands; `edit` allows file changes; `auto`, t

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 22 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 66 --> 194
    line [99, 106, 108, 114, 118, 76, 146, 148, 151, 154, 158, 164, 167, 170, 172, 173, 174, 175, 179, 183, 184, 184]
```

2026-10-28 99 → 2026-11-30 184（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `290d169a72d7` · [字段定义](../../DATASET.md)*
