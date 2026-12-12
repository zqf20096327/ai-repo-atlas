# fox-in-the-box-ai/fox-in-the-box

⭐ 92 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/fox-in-the-box-ai/fox-in-the-box) · [官网](https://foxinthebox.io) · 组织维护

**自托管私人 AI 助手桌面应用：一键安装 Docker 化 Hermes Agent**

将 Hermes Agent 与 Hermes WebUI 打包为桌面应用（Electron + Docker 容器）的自托管 AI 助手平台：提供流式聊天、26 个斜杠命令、跨会话语义记忆（mem0 + Qdrant，嵌入在本地计算）、多配置文件隔离、技能/MCP 集成、定时任务，以及经 Tailscale 的可选安全远程访问。安装方式包括 Windows/macOS 安装包、Linux/macOS 脚本与 Docker 命令；需要 Docker，Windows 需 WSL2 与 BIOS 硬件虚拟化。MIT 许可，数据存储于 ~/.foxinthebox。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话语义记忆：mem0 + 内置 Qdrant，嵌入由本地 nomic-embed-text-v1.5 生成
- 自动检测已安装的 Ollama 并一键切换本地模型
- 内置 Tailscale 集成，无需端口转发即可远程访问
- 流式聊天、实时转向、会话分支与后台任务

## 适用场景

- 在本机搭建不依赖云端的私人 AI 助手
- 通过手机或其他设备安全访问家中的助手
- 让助手跨会话记住偏好与项目上下文

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Fox in the Box bundles a full AI assistant — agent, chat UI, persistent memory, and secure remote access — into one
> L41: Fox in the Box runs a small private server on your computer inside something called a **Docker container** — think 
> L53: A practical tour of what's in the box. Most of this is wired up by the bundled Hermes Agent and Hermes WebUI; Fox i

## 星数曲线

```mermaid
xychart-beta
    title "fox-in-the-box-ai/fox-in-the-box 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-12"]
    y-axis "stars" 87 --> 93
    line [89, 88, 89, 90, 91, 92, 92]
```

2026-11-13 89 → 2026-12-12 92（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `4cce158d9a65` · [字段定义](../../DATASET.md)*
