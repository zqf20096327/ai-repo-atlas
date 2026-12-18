# linuztx/alter-zero

⭐ 203 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**给终端装一个 Rust 编写的编码 agent，兼顾安全研究与自动化**

Alter Zero 是用 Rust 编写的开源终端 AI 编码 agent，受 Claude Code 与 Codex CLI 启发，直接在项目目录内读取文件、修改代码、运行命令并检查结果；同样一套工具可用于网络安全研究、技术调查与日常自动化。关键机制包括权限模式与变更审批、任务清单跟踪、子代理/技能/钩子/MCP 扩展点、持久会话与内联图片，主打单一二进制与低内存占用（自测空闲 RSS 12.45 MiB）。安装支持 Linux/macOS 一行脚本、Windows PowerShell 脚本、npm、AUR 与源码编译，另提供 Kali 容器镜像。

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

- 单 Rust 二进制，自测空闲内存 12.45 MiB 并给出与 OpenCode/Claude Code/Codex CLI 的对比基准
- 支持订阅登录、API key、本地模型（Ollama/LM Studio）及任意 OpenAI 兼容 provider 配置文件扩展
- 权限模式、变更审批、任务清单与后台命令等执行控制机制
- 支持子代理、可复用技能、生命周期钩子与 MCP 服务器扩展

## 适用场景

- 让 agent 定位并修复失败测试、审查代码变更
- 审查仓库中的安全漏洞并追踪到具体代码
- 梳理陌生项目的认证流程等机制
- 编写自动化脚本处理日志并标记重复错误

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7: Read, build, debug, and review code with an agent that works alongside you.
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fbdde36cbfee` · [字段定义](../../DATASET.md)*
