# PKSaaS/session-terminal

⭐ 5 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/PKSaaS/session-terminal) · [官网](https://github.com/PKSaaS/session-terminal/releases/latest) · 组织维护

**给 Mac 用户的 Claude Code/Codex 图形窗口，无需终端技能**

一个 macOS 桌面应用，为 Claude Code 和 Codex 这类终端中的 AI agent 提供图形界面：读取 Claude Code 在 ~/.claude/projects 保存的会话，以聊天列表与浏览器式标签页呈现，支持定时启动 agent、语音输入、文件拖放、生成内容的实时预览面板，以及从 GitHub 浏览并一键安装 Claude skills。依赖本机已安装的 Claude Code（或 Codex）与 Python 3.9+，聊天数据保留在本地，服务器仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Claude Code 已保存会话并支持点击恢复（claude --resume）
- 定时 agent：按时间/星期自动启动，错过运行在开机后补跑
- Design 面板实时预览 agent 生成的页面/图片/视频/PDF 与 localhost 站点
- 语音输入、文件/截图拖入聊天、GitHub skills 一键安装（需 gh CLI）

## 适用场景

- 不熟悉终端但想使用 Claude Code/Codex 的 Mac 用户
- 定时自动执行例行任务（如每日订单清单、定时回复邮件）
- 多会话并行管理：分组标签、完成提醒、恢复历史会话
- 实时查看 agent 正在生成的页面或文档

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L12: Session Terminal puts a friendly Mac window around them:
> L50: source. It needs Claude Code or Codex
> L199: - Claude Code installed, so that `claude` works in your shell

## 星数曲线

```mermaid
xychart-beta
    title "PKSaaS/session-terminal 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-31 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `371502c8ce8c` · [字段定义](../../DATASET.md)*
