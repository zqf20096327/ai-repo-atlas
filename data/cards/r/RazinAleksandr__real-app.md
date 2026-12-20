# RazinAleksandr/real-app

⭐ 21 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RazinAleksandr/real-app) · [官网](https://real-agents.dev/) · 个人维护

**为开发者集中管理 Claude Code/Codex 会话的 macOS 原生应用**

面向同时运行多个编码 agent 会话的开发者：将 Claude Code 后台会话按 Space→Project→Chat 三层组织，用颜色状态标出哪些会话在工作、哪些在等待回应，支持全局快捷键发送输入、每 Space 独立账户与 macOS 桌面环境，以及扫码后从手机远程回复等待中的 agent。本地 Node 服务器读取会话列表与转录，不运行自己的 agent 循环。要求 Apple silicon、macOS 13.3+，会话须已安装 Claude Code。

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

- 状态地图与收件箱显示每个会话的工作/等待/打开状态
- ⌥Space 全局输入，将文本发送到已有上下文的会话
- 每 Space 独立的 Claude 与 Codex 账户及桌面环境
- 手机扫码远程访问，Noise NK 端到端加密

## 适用场景

- 同时跑多个编码会话时快速找到等待回应的那个
- 离开电脑时用手机回复 agent 的提问
- 按公司/客户/个人项目分 Space 隔离账户与文件夹

## 场景标签

 · 领域:开发者工具/编码 agent 管理界面

## 证据(README 行号)

> L143: - **Sessions**: regular Claude Code background sessions. Real starts, lists and attaches to them; it never runs it
> L172: No. Real runs on top of the Claude Code or Codex you have installed. Every chat stays a regular session you can at

## 星数曲线

```mermaid
xychart-beta
    title "RazinAleksandr/real-app 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 22
    line [3, 5, 6, 12, 15, 19, 21]
```

2026-12-09 3 → 2026-12-20 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `db4f088e9ccb` · [字段定义](../../DATASET.md)*
