# DanBradbury/copilot-chat.vim

⭐ 136 · Vim9 Script · MIT · 推送 2026-12-16 · [GitHub](https://github.com/DanBradbury/copilot-chat.vim) · 个人维护

**在 Vim 内使用 GitHub Copilot Chat 的插件**

将 GitHub Copilot Chat 功能嵌入 Vim 的插件：通过设备码流程完成 GitHub 账号注册，在聊天窗口发送提示并接收 Markdown 渲染的回复。提供模型选择弹窗、选中代码加入对话、聊天历史保存/加载、提示词模板、`#file:` 文件路径补全及 `/tab all` 宏等功能。要求 Vim 9.0+ 与有效的 GitHub Copilot 订阅；通过 vim-plug、Vundle、Pathogen 或 Vim 8+ 包机制安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Vim 内直接与 Copilot 对话，支持模型选择与用量统计命令
- `#file:` 智能文件路径补全与选中代码一键加入对话
- 聊天历史以 JSON 文件保存于本地数据目录，可命名/加载
- 回复以带语法高亮的 Markdown 渲染，无需 PrettyView

## 适用场景

- 在 Vim 中不切换窗口即可向 Copilot 提问
- 将选中代码发送给 Copilot 解释或重构
- 按项目保存并复用常用提示词模板

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Copilot Chat functionality without having to leave Vim.
> L80: 4. Start chatting with Copilot (`:CopilotChatOpen`, `:CopilotChat simple question`, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "DanBradbury/copilot-chat.vim 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-04", "2026-12-17"]
    y-axis "stars" 134 --> 137
    line [135, 136, 136]
```

2026-11-18 135 → 2026-12-17 136（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `719d92ba0e69` · [字段定义](../../DATASET.md)*
