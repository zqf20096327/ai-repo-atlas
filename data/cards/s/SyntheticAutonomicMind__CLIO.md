# SyntheticAutonomicMind/CLIO

⭐ 235 · Perl · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/SyntheticAutonomicMind/CLIO) · 个人维护

**纯 Perl 终端 AI 编码代理，端到端完成代码任务**

CLIO 是运行在终端中的 AI 开发代理与代理框架：给定任务后调查代码库、提出计划、经批准后实现、运行测试并提交 git。以 Perl 5.32+ 实现，不依赖 CPAN/pip/npm，仅用核心 Perl 与标准 Unix 工具。内置 9 个默认工具（文件操作、git、shell、记忆、网页、任务等），支持跨会话长期记忆、多代理并行协作、六层安全模型（密钥脱敏、路径授权、Unicode 注入过滤、沙箱与 Docker 容器隔离）。提供 --sandbox、clio-container 等隔离选项，SSH 部署到多机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端任务流：调查→计划→实现→测试→提交，可随时中断并在下次会话恢复
- 支持 24 个 AI 提供商，含 GitHub Copilot OAuth 登录与本地 llama.cpp/LM Studio
- 跨会话长期记忆与多代理协作（文件/git 锁 + Unix socket 消息总线）
- 六层安全机制：密钥脱敏、风险分级命令审批、沙箱与容器隔离

## 适用场景

- 在终端里让 AI 代理修复 bug 并补充回归测试
- 在无法使用 GUI 的服务器/SSH 环境中进行 AI 辅助开发
- 用本地模型后端保持代码上下文不出本机
- 多台机器并行部署代理处理批量代码任务

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A terminal-native AI development agent and extensible agent harness. The model does the reasoning - CLIO provides 
> L9: Give CLIO a task and it works through it end to end - investigates your codebase, proposes a plan, implements after 
> L11: CLIO is a Perl-based agent harness that works anywhere Perl runs. No CPAN, no pip, no npm - just core Perl and stan

## 星数曲线

```mermaid
xychart-beta
    title "SyntheticAutonomicMind/CLIO 星数(近 4 点)"
    x-axis ["2026-11-15", "2026-11-19", "2026-12-06", "2026-12-14"]
    y-axis "stars" 232 --> 236
    line [233, 234, 235, 235]
```

2026-11-15 233 → 2026-12-14 235（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5d0381d8848b` · [字段定义](../../DATASET.md)*
