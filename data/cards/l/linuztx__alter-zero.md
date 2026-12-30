# linuztx/alter-zero

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**给终端接入编码/安全/自动化 agent 的 Rust 工具**

Rust 编写的开源终端编码 agent，在项目目录内读取文件、编辑代码、运行命令并检查结果；同套工具可用于安全研究、技术调查与日常自动化。提供权限模式、变更审查、任务清单与持久会话等控制机制，支持子 agent、技能、hooks 与 MCP server 扩展。单二进制分发，内置离线演示模式；无模型配置时仅展示脚本化回合。基准表给出与 Codex CLI、Claude Code 等的启动、CPU 与内存测量数据及复现步骤。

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

- 单 Rust 二进制，README 附启动/CPU/RAM 基准数据与复现步骤
- 权限模式、diff 审查与任务清单的可控执行流程
- 支持子 agent、技能、hooks 与 MCP server 扩展
- 无配置时提供离线脚本化演示模式

## 适用场景

- 在终端里让 agent 定位并修复测试失败的原因
- 审查代码仓库中的安全漏洞并追踪到具体代码
- 梳理项目认证流程等结构性问题
- 让 agent 编写日志汇总与报错标记脚本

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 181 --> 217
    line [184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 212, 214, 214]
```

2026-12-01 184 → 2026-12-30 214（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b1eada8f0e76` · [字段定义](../../DATASET.md)*
