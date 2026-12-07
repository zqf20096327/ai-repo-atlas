# cyrus-cai/notchi

⭐ 40 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/cyrus-cai/notchi) · [官网](https://notch.website/) · 个人维护

**Mac 用户在刘海/菜单栏使用的个人 AI 助手应用**

Notchi 是一款开源 macOS 应用，驻留在菜单栏/刘海位置，用户可直接向其提问：联网搜索回答、追问保留上文、统一会话记忆、按时间文本生成提醒事项、数字以图表呈现，并可执行系统命令完成任务。通过 BYOK（自带 API key）直连用户自己的模型服务商，聊天与记忆数据保留在本地，无需注册，设置中的 Audit 页面列出其发出的每个请求。通过 Homebrew cask 安装，MIT 许可。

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

- 驻留 Mac 刘海/菜单栏的问答入口，支持联网搜索与追问上下文
- 将含时间的文本转为提醒事项，数字答案渲染为图表
- 可调用系统命令自主完成任务
- 本地数据存储、无注册、自带 API key、请求可审计

## 适用场景

- 在菜单栏随时向 AI 提问并保留会话记忆
- 把带时间的指令快速变成系统提醒
- 把项目任务交给 Codex/Claude Code/Cursor 等 agent 处理
- 在不经过第三方中转的情况下直连自己的模型服务商

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **Your personal AI, 100% in your control.** Born in the Mac notch — now beyond it.
> L46: **Agents** — Hand a project to Codex, Claude Code or Cursor
> L58: - **Bring your own key** — Connect your model provider directly, without Notchi in between

## 星数曲线

```mermaid
xychart-beta
    title "cyrus-cai/notchi 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-06", "2026-12-07"]
    y-axis "stars" 32 --> 41
    line [33, 35, 36, 37, 38, 39, 40, 40]
```

2026-11-07 33 → 2026-12-07 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bdd81728f320` · [字段定义](../../DATASET.md)*
