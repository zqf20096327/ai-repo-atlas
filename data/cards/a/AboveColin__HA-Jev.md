# AboveColin/HA-Jev

⭐ 92 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/AboveColin/HA-Jev) · [官网](https://jev.cdevries.dev/) · 个人维护

**Home Assistant 集成：用决策模型回答家庭问题并转为可自动化实体**

将 TypeSafe Jev 决策模型接入 Home Assistant：每个问题配置为传感器，输出概率、选项分布或分数值实体；提供五个动作（noul/choice/score/ask/box）供自动化调用并返回响应变量；附带 AI Task 实体响应 ai_task.generate_data 与 2026.11+ 的 ai_task.evaluate，可设为决策默认；为 Assist 提供会话代理；支持附加摄像头快照、定位图中物体；报告每日调用与 token 成本并有预算；内置 25 个蓝图与 15 个示例。需 Home Assistant 2026.9+ 与 API key。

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

- 问题即传感器：概率/选项分布/分数三类实体可直接自动化
- 五个动作在自动化内返回响应变量，AI Task 支持 generate_data 与 evaluate
- 会话代理接入 Assist，动作可附带摄像头快照并定位图中物体
- 25 个一键导入蓝图，报告每日调用与 token 成本及预算

## 适用场景

- 把'洗衣机忘关/开窗开着暖气'这类情况做成自动化判断
- 用语音通过 Assist 提问并获得数值化回答
- 按每日 token 预算监控集成开销
- 利用摄像头快照让动作基于画面回答问题

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: back. Jev is a decision model, not a chat model. It answers a typed question with a
> L25: - Questions become sensors: a probability,
> L40: - A conversation agent for Assist routes

## 星数曲线

```mermaid
xychart-beta
    title "AboveColin/HA-Jev 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 78 --> 93
    line [80, 81, 82, 79, 88, 89, 90, 91, 92, 92]
```

2026-10-28 80 → 2026-11-30 92（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `05a8d974d98a` · [字段定义](../../DATASET.md)*
