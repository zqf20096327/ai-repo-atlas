# linuztx/alter-zero

⭐ 215 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**给开发者的轻量终端编码 agent，兼顾安全研究与自动化**

Rust 编写的开源终端 AI 编码 agent，在工作目录内读取文件、编辑代码、运行命令并检查结果；主打低内存占用与持久会话，支持子 agent、skills、hooks 与 MCP 服务器扩展。通过 /login 接入订阅服务、API 提供商或本地模型服务器（Ollama、LM Studio），也可在 providers.toml 中添加任意 OpenAI 兼容后端。提供 install.sh/PowerShell 脚本、npm、AUR、源码编译及 Kali Docker 容器等多种安装方式。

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

- 单个 Rust 二进制，基准数据显示低空闲 CPU 与内存占用
- 接入 17 种模型提供商，含 Ollama/LM Studio 本地模型
- 支持子 agent、可复用 skills、hooks 与 MCP 服务器扩展
- 权限模式与变更审核控制执行过程

## 适用场景

- 让 agent 定位并修复失败的测试
- 对仓库做安全漏洞审查并溯源到代码
- 梳理陌生项目的认证流程等机制
- 编写日志汇总与报错标记脚本

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L195: |**Ollama**|Local model: enter your server's address, which is tested before it's saved; no key required.|Run infe

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 181 --> 218
    line [184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 212, 214, 215, 215]
```

2026-12-03 184 → 2027-01-01 215（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `41888a494b69` · [字段定义](../../DATASET.md)*
