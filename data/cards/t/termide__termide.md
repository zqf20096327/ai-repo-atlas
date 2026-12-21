# termide/termide

⭐ 202 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/termide/termide) · [官网](https://termide.github.io) · 组织维护

**面向桌面与服务器的多合一终端工作台，内置编码 agent**

单一静态 Rust 二进制提供的 TUI 工作台，集代码编辑器（LSP、调试器、十六进制编辑）、双面板文件管理器（SFTP/FTP/SMB/NFSv3）、终端、git 面板、数据库查看器与编码 agent。agent 支持任意 OpenAI 或 Anthropic 兼容端点，可按工具调用授权、使用本地模型，所有系统提示词为可读可覆盖的文件；未配置模型时其余功能照常工作。支持 SSH 断连后保持会话的 detached 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑器、文件管理器、终端、git、数据库查看器与编码 agent 集成于单一 TUI 二进制
- 编码 agent 支持任意 OpenAI/Anthropic 兼容端点，含本地模型，代码不出本机
- 每个工具调用授权、检查点回滚、子代理并行、可通过 Agent Client Protocol 运行外部 agent
- SFTP/FTP/FTPS/SMB/NFSv3 纯 Rust 实现与加密密码保管库

## 适用场景

- 在服务器上通过 SSH 用一个二进制完成编辑、文件传输与 git 操作
- 用本地模型让 agent 修改代码且代码不出机器
- 断线后恢复 SSH 上运行的编辑器与任务
- 在一个界面里查看 SQLite/PostgreSQL/MySQL 数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An all-in-one terminal workspace for your workstation and your servers: code editor with LSP, dual-pane file manager
> L121: **Do I have to use the AI agent?** No. No provider or model is set by default, so the agent does nothing and sends

## 星数曲线

```mermaid
xychart-beta
    title "termide/termide 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 188 --> 203
    line [189, 190, 191, 192, 193, 195, 196, 197, 199, 200, 201, 202]
```

2026-11-22 189 → 2026-12-21 202（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5113cdefc48b` · [字段定义](../../DATASET.md)*
