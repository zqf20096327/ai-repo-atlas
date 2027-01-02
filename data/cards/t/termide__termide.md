# termide/termide

⭐ 206 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/termide/termide) · [官网](https://termide.github.io) · 个人维护 · 中文 README

**面向桌面与服务器的多合一终端工作台，内置编码 Agent**

以单一 Rust 静态二进制交付的终端工作台：带 LSP 的编辑器、双窗格文件管理器（SFTP/FTP/FTPS/SMB/NFSv3）、集成终端、git 面板、数据库查看器、十六进制编辑器与资源监视器。AI 部分为内置编码 Agent：接入任意 OpenAI/Anthropic 兼容端点，支持审批/自动模式、计划模式、子代理、MCP 服务器与 Agent Client Protocol 外接代理；未配置模型时其余功能照常使用。提供 headless 模式供脚本与 CI 调用，安装方式覆盖脚本、包管理器与预编译二进制。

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

- 单一静态二进制，无运行时依赖，支持 Alpine/distroless/Termux
- 内置编码 Agent：自定义审批级别、计划模式、子代理、MCP 服务器
- 任意 OpenAI/Anthropic 兼容端点，含本地 llama.cpp/Ollama/vLLM
- Detached 实例在 SSH 断开后保持工作区运行（Unix）

## 适用场景

- 在服务器上通过 SSH 进行代码编辑、文件传输与 git 操作
- 让内置 Agent 修改代码并用审查模型把关
- 用本地模型处理代码，数据不出机器
- 在 CI/脚本中以 headless 方式运行编码 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An all-in-one terminal workspace for your workstation and your servers: code editor with LSP, dual-pane file manager
> L121: **Do I have to use the AI agent?** No. No provider or model is set by default, so the agent does nothing and sends
> L45: **Termide = Editor + File Manager + Terminal + Git + Agent in one TUI application.**

## 星数曲线

```mermaid
xychart-beta
    title "termide/termide 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 192 --> 206
    line [193, 195, 196, 197, 199, 200, 201, 202, 203, 204, 205, 205]
```

2026-12-04 193 → 2027-01-02 205（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `32f64089908b` · [字段定义](../../DATASET.md)*
