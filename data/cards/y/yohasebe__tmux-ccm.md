# yohasebe/tmux-ccm

⭐ 18 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yohasebe/tmux-ccm) · 个人维护

**tmux 插件：并行管理多项目 Claude Code 会话的注意力面板**

面向同时在多个项目中运行 Claude Code 的开发者的 tmux 插件。将每个 Claude 会话注册为带实时状态检测（BUSY/IDLE/PERMIT）的 tmux 窗口，提供弹出式 dashboard、树状视图、按项目显示 git 分支与监听端口、窗口快照恢复、桌面通知、跨项目消息投递（忙时排队转发）、空闲会话 10 分钟自动退出回收资源，并显示各项目权限模式。依赖 tmux 3.2+、Python 3.9+、jq、fzf 与 Claude Code v2.1.107+；经 TPM 或 git clone 安装。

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

- 实时状态检测与 dashboard：按紧急度排序并一键跳转到待处理项目
- 跨项目消息发送，PERMIT-safe 门控与忙时 store-and-forward 排队
- 空闲 Claude Code 会话 10 分钟自动退出并可在回到项目时恢复
- 快照保存/恢复项目窗口，支持 Agent Teams 与第二 agent CLI 并存

## 适用场景

- 同时推进 4 个以上项目的 Claude Code 会话管理
- 多项目并行时不错过权限确认请求
- 通过桌面通知与状态栏只关注需要人工介入的项目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: ccm is a tmux plugin for developers who run Claude Code across several projects at once. Each Claude session becomes
> L9: It's effectively an **attention manager**: every project gets a state (BUSY / IDLE / waiting for permission), the da

## 星数曲线

```mermaid
xychart-beta
    title "yohasebe/tmux-ccm 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-27 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4d09c3e1f901` · [字段定义](../../DATASET.md)*
