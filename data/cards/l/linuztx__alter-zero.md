# linuztx/alter-zero

⭐ 186 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**终端内运行的 Rust 编码 agent，支持多模型接入**

用 Rust 编写的开源终端 AI coding agent，在项目目录内直接读取文件、编辑代码、运行命令并检查结果。核心机制包括四种权限模式（manual/edit/auto/master）、审批提示下的变更审查、checkpoint 快照与回退、子代理/技能/钩子/MCP 服务器扩展，以及无界面的一次性问答模式（-p，可输出 JSON 与退出码供脚本与 CI 使用）。支持 Linux 与 macOS，单二进制设计，无配置 provider 时进入离线演示模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制、低内存占用的终端 agent，支持并行与后台命令
- 四种权限模式与审批提示，checkpoint 快照可回退文件
- 12 个内置 provider 连接方式，含 Ollama/LM Studio 本地模型与 OpenAI 兼容自定义 provider
- 无界面模式（-p）输出到 stdout/JSON，可嵌入脚本、cron 与 CI

## 适用场景

- 在终端里让 agent 定位并修复失败的测试
- 审计代码仓库中的安全漏洞并给出修复建议
- 梳理不熟悉项目中的认证与访问控制逻辑
- 在 CI 或 cron 中无人值守地运行自动化任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L38: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L161: Connect to a supported subscription service, API provider, or local model server. Use `/login` to connect and `/mo

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05"]
    y-axis "stars" 65 --> 197
    line [118, 76, 146, 148, 151, 154, 158, 164, 167, 170, 172, 173, 174, 175, 179, 183, 184, 185, 186]
```

2026-11-02 118 → 2026-12-05 186（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d742a2ceae85` · [字段定义](../../DATASET.md)*
