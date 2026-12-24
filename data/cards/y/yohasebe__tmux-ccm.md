# yohasebe/tmux-ccm

⭐ 18 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yohasebe/tmux-ccm) · 个人维护

**为并行运行 Claude Code 的开发者管理多会话状态的 tmux 插件**

ccm 是面向在多个项目同时运行 Claude Code 的开发者的 tmux 插件：每个会话映射为带状态检测的 tmux 窗口（BUSY/IDLE/PERMIT），仪表盘按紧迫度排序并显示 git 分支与监听端口，状态栏标记与桌面通知指明需要处理的项目；跨项目消息投递支持忙时排队转发。空闲会话 10 分钟自动退出释放资源并可自动重启。依赖 tmux 3.2+、Python 3.9+、jq、fzf 及 Claude Code v2.1.107+，经 TPM 或 git clone 安装。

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

- 实时会话状态检测（BUSY/IDLE/PERMIT）与按紧迫度排序的弹出仪表盘
- 跨项目消息投递，目标忙时队列转发（store-and-forward）
- 空闲会话 10 分钟自动退出释放内存与 CPU，可自动重启恢复
- 快照保存并在 tmux 重启后恢复项目窗口

## 适用场景

- 在多个项目并行运行 Claude Code，快速定位需要审批的会话
- 通过桌面通知只关注需要处理的项目
- 向其他项目的 Claude 会话发送提示词并安全排队

## 场景标签

 · 领域:开发者工具/终端会话管理

## 证据(README 行号)

> L7: ccm is a tmux plugin for developers who run Claude Code across several projects at once. Each Claude session becomes
> L43: - **Agent Teams Compatible** — Works alongside Claude Code's Agent Teams: manage projects with ccm while running pa
> L52: - Claude Code **v2.1.107+**

## 星数曲线

```mermaid
xychart-beta
    title "yohasebe/tmux-ccm 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-25 17 → 2026-12-24 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dbf31b858705` · [字段定义](../../DATASET.md)*
