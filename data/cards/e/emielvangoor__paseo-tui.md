# emielvangoor/paseo-tui

⭐ 17 · Go · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/emielvangoor/paseo-tui) · 个人维护

**Paseo 的键盘优先终端客户端：在终端运行与操控编码 agent**

基于 Go 与 Bubble Tea 构建的 TUI 客户端，连接本地或远程 Paseo daemon（SSH/TCP），以项目→工作区→agent 标签页的结构在终端内运行与操控 Claude Code、Codex、Copilot、OpenCode、Oh My Pi 等编码 agent。实时流式展示 agent 状态、转录、权限请求与提问；支持中途切换模型、fork 会话、子代理追踪、语法高亮 diff、用量额度面板与模糊搜索。独立社区项目，与 Paseo 官方无隶属关系。运行需 Paseo daemon、JS 运行时（通常由 Paseo 应用内建）及支持真彩色的终端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时流式展示 agent 状态、转录、权限与提问，无轮询
- 发送追问、粘贴图片、中途切换模型/thinking/模式，fork agent 为新标签
- 用量面板显示各 provider 账户的会话/周窗口限额与重置倒计时
- macOS/Linux/Windows 单一二进制分发（arm64/amd64），带签名校验的自更新

## 适用场景

- 在终端内并行运行并操控多个 AI 编码 agent
- 通过 SSH 连接远程 daemon 管理服务器上的 agent 会话
- 查看 agent 的 token 用量、成本与上下文窗口占用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Paseo runs AI coding agents (Claude Code, Codex, Copilot, OpenCode, Oh My Pi, and more) in isolated workspaces
> L15: away. paseo-tui gives you the desktop app's model (**projects → workspaces → agent tabs**) as a snappy TUI.
> L19: > paseo-tui is an independent, community-built client. It is not affiliated with or endorsed by the Paseo project.

## 星数曲线

```mermaid
xychart-beta
    title "emielvangoor/paseo-tui 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-27"]
    y-axis "stars" 6 --> 18
    line [7, 9, 10, 11, 12, 13, 14, 15, 17, 17]
```

2026-11-28 7 → 2026-12-27 17（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5a900604078c` · [字段定义](../../DATASET.md)*
