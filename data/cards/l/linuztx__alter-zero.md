# linuztx/alter-zero

⭐ 187 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**终端里的开源编码 agent，兼顾安全研究与自动化任务**

用 Rust 编写的开源终端 AI 编码 agent，灵感来自 Claude Code 与 Codex CLI。它在项目目录内直接读取文件、执行编辑、运行命令并核对结果，亦可用于安全漏洞排查、技术调研与日常自动化。提供四种权限模式、审批提示、任务清单、后台命令与脚本化单次调用（-p）。通过 /login 接入订阅、API 或本地模型服务，支持自定义 OpenAI 兼容 provider；单二进制设计，安装脚本支持 SHA-256 校验。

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

- 单 Rust 二进制，专注低内存占用与终端原生体验
- 四种权限模式（manual/edit/auto/master）与审批提示控制执行
- 可接入订阅、API 与本地模型（Ollama/LM Studio），支持自定义 OpenAI 兼容 provider
- 支持子代理、技能、生命周期钩子与 MCP 服务器扩展

## 适用场景

- 在终端里让 agent 定位并修复失败的测试
- 审查代码仓库中的安全漏洞并给出修复建议
- 用脚本、cron 或 CI 步骤无界面调用 agent 完成单次任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L36: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L42: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 142 --> 190
    line [146, 148, 151, 154, 158, 164, 167, 170, 172, 173, 174, 175, 179, 183, 184, 185, 186, 185, 185]
```

2026-11-08 146 → 2026-12-08 185（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b2713d190f09` · [字段定义](../../DATASET.md)*
