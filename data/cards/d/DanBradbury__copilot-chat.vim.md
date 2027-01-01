# DanBradbury/copilot-chat.vim

⭐ 136 · Vim9 Script · MIT · 推送 2026-12-29 · [GitHub](https://github.com/DanBradbury/copilot-chat.vim) · 个人维护

**在 Vim 内使用 GitHub Copilot 聊天的插件**

一个 Vim 插件，在编辑器内提供 Copilot Chat 功能：通过 `:CopilotChat` 系列命令打开聊天窗口、选择模型、保存/加载会话历史，支持 `#file:` 文件路径补全、`/tab all` 宏、选中代码加入聊天、提示词模板与 Markdown 渲染回复。需要 Vim 9.0+ 和有效的 GitHub Copilot 订阅，首次使用经浏览器完成设备注册。面向使用 Vim 并已有 Copilot 订阅的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 12 个 :CopilotChat 命令（打开/重置/保存/模型选择/用量统计等）
- `#file:` 智能文件路径补全与 `/tab all` 标签页展开宏
- 聊天历史以 JSON 保存于 ~/.vim/copilot-chat/history/
- 回复以带语法高亮的 Markdown 渲染，代码块可一键复制

## 适用场景

- 在 Vim 中不切换窗口直接与 Copilot 对话
- 选中一段代码让 Copilot 解释或修改
- 保存常用提示词模板复用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: Copilot Chat functionality without having to leave Vim.
> L20: - Active GitHub Copilot subscription
> L83: 4. Start chatting with Copilot (`:CopilotChatOpen`, `:CopilotChat simple question`, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "DanBradbury/copilot-chat.vim 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-01"]
    y-axis "stars" 134 --> 137
    line [135, 136, 136]
```

2026-12-03 135 → 2027-01-01 136（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7052e9a0a198` · [字段定义](../../DATASET.md)*
