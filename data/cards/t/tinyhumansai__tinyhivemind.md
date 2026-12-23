# tinyhumansai/tinyhivemind

⭐ 24 · Rust · GPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/tinyhumansai/tinyhivemind) · [官网](https://github.com/tinyhumansai/tinyhivemind/wiki) · 个人维护

**给多 agent 系统提供群体决策机制的 Rust 库**

将生物学中的群体决策机制——共鸣感知、交叉抑制、共识形成、信息素衰减与响应阈值——实现为对会话记录（transcript）的确定性整数折叠运算，供应用通过自身的工具接口暴露给 agent 使用。宿主应用持有会话记录，库通过 step 函数读取输入并返回下一步动作，保证逐字节可复现；另提供房间/席位（desk）、提及语法与跨席位转介（referral）机制。内置合成决策任务基准。以 Rust 库形式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群体决策机制（共鸣感知/交叉抑制/信息素衰减）实现为确定性整数折叠
- 会话记录由宿主应用持有，episode 逐字节可复现
- 跨席位 referral 机制与终止保证（收敛/死锁/耗尽均可命名）
- 附带 5000 房间合成决策任务基准与多面任务对照表

## 适用场景

- 多个 agent 需要对同一问题达成可追溯的集体决策
- 需要为多 agent 协作补充终止条件与死锁判定
- 并行子决策场景下按席位拆分任务以利用上下文窗口

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Quorum sensing, cross-inhibition, stigmergy, salience decay and response
> L7: already owns. Hosts expose episode tools through their own tool interface.
> L35: channel. tinyhivemind implements those mechanisms.
> L48: fold reads what you hand it and returns what should happen next. The host owns

## 星数曲线

```mermaid
xychart-beta
    title "tinyhumansai/tinyhivemind 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-20", "2026-12-23"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-24 21 → 2026-12-23 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `98519eacf99b` · [字段定义](../../DATASET.md)*
