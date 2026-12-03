# axocoatl/axocoatl

⭐ 74 · Rust · Apache-2.0 · 推送 2026-10-30 · [GitHub](https://github.com/axocoatl/axocoatl) · [官网](https://axocoatl.ai) · 个人维护

**无人值守运行编码 agent 的宿主：执行检查、评审并出具签收回执**

一个开源 Rust 可执行文件，提供托管编码 agent 的运行环境：用户在仓库中提出改动请求，在仪表盘中跟踪会话（对话、文件、预览、终端、Git）。宿主按配置运行检查，并启动一个独立的只读评审模型，每次运行以 CI 退出码结束并产出可离线验证的签名字回执，记录判定、模型、检查与文件哈希。Writer 支持 Claude Code、Codex、Ollama 或 OpenRouter；仓库工具默认在本地 rootless Podman 中运行。已验证的安装路径为 Apple 芯片 macOS 与 Ubuntu 24.04。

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

- 宿主强制运行检查并由不同模型完成只读评审，失败轮次保留可追溯
- 每次运行产出签名回执，记录模型、检查、评审与文件哈希，可离线验证
- Writer 可选 Claude Code、Codex、Ollama、OpenRouter，支持本地与托管模型
- 内置 headless fix loadout 与仪表盘两种工作方式

## 适用场景

- 无人值守让编码 agent 修问题并自动跑检查与评审
- 保留每次 agent 改动的签名证据用于事后审计
- 用本地小模型配合更强评审模型的组合完成任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Run coding agents unattended, and let the host decide when they are done.**
> L93: For unattended fixes, choose a writer and a different reviewer. The host runs
> L114: One open-source Rust executable. No Axocoatl account or product telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "axocoatl/axocoatl 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-12-03"]
    y-axis "stars" 70 --> 75
    line [72, 71, 73, 74, 74]
```

2026-10-31 72 → 2026-12-03 74（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2b2c5c9a09e1` · [字段定义](../../DATASET.md)*
