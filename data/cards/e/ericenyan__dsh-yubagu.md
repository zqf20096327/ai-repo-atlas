# ericenyan/dsh-yubagu

⭐ 5 · JavaScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/ericenyan/dsh-yubagu) · 个人维护 · 中文 README

**给 DeepSeek Harness 用的插件：AI 开口前撞词表拦截八股句**

面向 DeepSeek Harness 的插件，治理中文社区所称「鱼八股」的 AI 固定套话。机制分三层：每轮在 systemPrompt.context 注入提醒钩子；要发出的整句通过 yubagu_collide 工具做纯字面匹配，按 hard/soft/shape 三档返回命中，撞上则整句退回重说而非替换同义词；每次撞击写入 data/ledger.json 并在面板展示统计。限制：机器只做字面匹配不做语义判定，shape 档仅记嫌疑，最终判断留给说话的人；提供可选的外部发信通道留痕（不拦截）。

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

- yubagu_collide 工具纯字面匹配，hard/soft/shape 三档命中
- 撞上整句退回重说，不做同义词替换
- 面板提供统计、回填判定与「没递去撞」标红
- 外部发信通道 pre-execute 撞击留痕（只留痕不拦截）

## 适用场景

- 给 DeepSeek Harness 会话拦截评论区八股套话
- 按天统计拦截率并回填人工判定
- 对不走消息流的外发工具做撞击留痕

## 场景标签

 · 领域:LLM 基础设施/插件

## 证据(README 行号)

> L3: 一个给 DeepSeek Harness 用的插件：**在 AI 开口之前，先把它准备说的那句话拿去撞一次词表。**
> L26: |**② 撞一下** 工具 `yubagu_collide`|纯字面匹配，返回三档命中。撞上了整句退回重说。|

## 星数曲线

```mermaid
xychart-beta
    title "ericenyan/dsh-yubagu 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-03 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `64d698a44a3e` · [字段定义](../../DATASET.md)*
