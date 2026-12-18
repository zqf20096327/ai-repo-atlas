# linuztx/alter-zero

⭐ 196 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**为开发者和安全研究者提供终端内编码 agent**

Rust 编写的开源终端 AI 编码 agent，受 Claude Code 与 Codex CLI 启发，直接在项目内读取文件、编辑、运行命令并检查结果。核心聚焦编码，可扩展用于安全研究、技术调查与日常自动化。通过订阅、API key 或本地服务器接入模型；可添加 subagents、技能、hooks 和 MCP 服务器扩展。以单二进制分发，支持脚本安装、npm、cargo 源码构建，并提供 Kali 容器镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 单二进制，README 给出与其他编码 agent 的空闲内存对比数据
- 支持多种模型接入：订阅、API key、Ollama/LM Studio 本地模型、OpenAI 兼容自定义 provider
- 可扩展 subagents、技能、生命周期 hooks、MCP 服务器
- 提供 Kali Linux 容器运行方式，面向安全研究场景

## 适用场景

- 在终端里让 agent 读代码、改代码、调试并运行测试
- 对代码仓库做安全漏洞审查与技术调查
- 通过本地模型在离线/私有环境运行编码 agent
- 编写自动化脚本处理日志等日常任务

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L36: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L42: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 170 --> 198
    line [172, 173, 174, 175, 179, 183, 184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196]
```

2026-11-19 172 → 2026-12-18 196（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `60e14d70ba26` · [字段定义](../../DATASET.md)*
