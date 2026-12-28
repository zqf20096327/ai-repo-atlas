# cuter74-dev/wowTerminal

⭐ 17 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/cuter74-dev/wowTerminal) · [官网](https://wowterminal.oopnwow.com/) · 个人维护

**面向开发者的感知上下文 AI 终端，集成 SSH 与 SFTP 管理**

基于 Tauri/Rust + React 构建的桌面终端应用，包含三块功能：读取终端输出、感知当前系统环境（OS/shell/cwd）的多后端 AI 助手，可将回答中的命令抽取为一键发送卡片；SSH 主机管理器（主机分组、密钥管理、TOFU 主机密钥校验、加密凭据存储）；双栏 SFTP 文件浏览器。另提供对本地、SSH 及 tmux 内 AI 编码 Agent（Claude Code/Codex/Gemini CLI）运行状态的标签页指示、通知与集中列表管理。AI 助手对接任意 OpenAI 兼容端点，支持会话恢复与多语言 UI。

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

- 多后端 AI 助手：任意 OpenAI 兼容端点（OpenAI/Ollama/vLLM/TGI 等）
- 命令卡片一键发送到终端，并附加当前面板输出作为上下文
- 检测 Claude Code/Codex/Gemini CLI 的运行与等待状态（本地/SSH/tmux），支持批量下发指令
- AES-256-GCM 加密存储密钥与口令，TOFU 主机密钥校验

## 适用场景

- 通过 SSH 管理多台服务器并在同一应用里上传下载文件
- 让 AI 助手读取报错并给出可执行的修复命令
- 集中监控多台服务器上 tmux 中运行的编码 Agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: A context-aware AI terminal — a chat assistant that reads your terminal,
> L51: - **AI assistant (multi-backend)**
> L57: - **SSH manager**

## 星数曲线

```mermaid
xychart-beta
    title "cuter74-dev/wowTerminal 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-28"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-29 16 → 2026-12-28 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1374ed60e931` · [字段定义](../../DATASET.md)*
