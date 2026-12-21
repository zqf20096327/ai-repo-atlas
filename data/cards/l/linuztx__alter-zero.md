# linuztx/alter-zero

⭐ 204 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**Rust 编写的终端编码 agent，覆盖编码、安全研究与自动化**

一个用 Rust 编写的开源终端 AI 编码 agent，灵感来自 Claude Code 与 Codex CLI。它直接在项目目录内工作：读取文件、编辑代码、运行命令并检查结果，也可用于安全漏洞排查、技术调研与日常自动化任务。机制上提供权限模式、变更审查、任务清单、持久会话、子代理、技能、hooks 与 MCP 服务器扩展；单个 Rust 二进制，README 给出与其他 agent 的空闲内存对比数据。通过安装脚本、npm、AUR、Docker 镜像或源码编译获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制，README 给出空闲内存基准数据（12.45 MiB）
- 支持权限模式、diff 审查与任务清单的执行控制
- 可扩展子代理、技能、生命周期 hooks 与 MCP 服务器
- 支持订阅、API key 与本地模型（Ollama/LM Studio）多类接入方式

## 适用场景

- 让 agent 定位并修复失败的测试
- 审查仓库中的安全漏洞并追踪到代码
- 梳理陌生项目中认证等机制的实现方式
- 编写脚本处理日志并标记重复错误

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L183: Connect to a supported subscription service, API provider, or local model server. Use `/login` to connect and `/mo

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 171 --> 207
    line [174, 175, 179, 183, 184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 204]
```

2026-11-22 174 → 2026-12-21 204（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `08e4aba7f1ae` · [字段定义](../../DATASET.md)*
