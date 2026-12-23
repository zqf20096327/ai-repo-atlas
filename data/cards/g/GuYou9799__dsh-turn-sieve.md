# GuYou9799/dsh-turn-sieve

⭐ 4 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/GuYou9799/dsh-turn-sieve) · [官网](https://www.npmjs.com/package/dsh-turn-sieve) · 个人维护 · 中文 README

**DSH 聊天插件的上下文清理工具：筛除无用回合省 token**

面向 DeepSeek Harness（DSH）0.3.0-rc.4 的插件，在会话界面增加「回合筛」面板与消息级「筛除」入口，把会话按整段问答或单条消息列出并估算 token，勾选后通过向 Session 追加空 system/message 事件并替换 surface 区间，使内容不再进入后续模型上下文；原始日志保留，支持撤销最近一次删除，并注册 turn_sieve Agent 工具供助手代为执行。仅支持活动会话，撤销仅一层且存于内存，要求 Node >= 24.9.0。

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

- 按整段问答或单条消息筛除上下文，并显示 token 估算与工具调用数
- 原始日志不修改，通过 surface 替换实现，可撤销最近一次删除
- 注册 turn_sieve Agent 工具（list/prune/undo），与界面共用 Host 逻辑
- 提供会话日志审计与修复脚本 audit-session.mjs

## 适用场景

- 清理多轮会话中走错方向的尝试与重复排错过程，缩短后续上下文
- 删除单条冗长的工具输出或无关寒暄
- 误删后一键恢复最近一次删除的内容

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L19: DSH 的会话日志是只追加的：一旦聊长了，早期的寒暄、走错方向的尝试、重复的排错过程就会一直占着上下文。`dsh-turn-sieve` 在会话右上角的工具区加了一个「回合筛」入口，把当前会话按**整段问答**或**单条消息**列
> L17: > 不用新开会话，也能把一段对话里不再有价值的问答或单条消息从后续上下文中筛掉，并且可以撤销上一次删除。

## 星数曲线

```mermaid
xychart-beta
    title "GuYou9799/dsh-turn-sieve 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-20 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1483123fe1ec` · [字段定义](../../DATASET.md)*
