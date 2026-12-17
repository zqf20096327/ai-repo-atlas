# Spiro-12/silent-speech

⭐ 4 · TypeScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/Spiro-12/silent-speech) · [官网](https://spiro-12.github.io/silent-speech/) · 个人维护

**用 AirPods 运动传感器在 Mac 上无声识别默念句子的辅助工具**

读取 AirPods 头部追踪运动传感器的数据（约 50Hz），通过 Chrome 仪表盘用 DTW 算法与用户预先录制的样本比对，识别 7 个固定默念句子并触发对应 Mac 动作（发短信、调音量、播音乐、读日历、报警等）。需先由每人口述录制训练样本，仅支持这 7 个句子、非听写；数据全部留在本地，App 默认未激活，发短信有 70% 置信度门槛与 30 秒冷却。仅作者一人测试过，跨耳识别率明显下降。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AirPods 运动传感器 + DTW 序列比对识别默念句子
- 7 个固定句子各绑定真实 Mac 动作（短信/音量/日历/报警）
- 浏览器内置演示：真实会话回放与假数据试用
- 数据本地处理，配对码机制与 Armed 安全开关

## 适用场景

- 术后或疾病期间暂时无法出声说话时用默念操控 Mac
- 图书馆、办公室等安静场合无声触发手机短信
- 照看婴儿时双手/声音不可用的情况下发出求助警报

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Wear your AirPods and mouth a sentence with no sound. The motion sensor inside the AirPods feels your jaw move,
> L96: 3. The dashboard compares your take with the takes you recorded (a method called DTW, which lines up two motions
> L118: Limits: 7 fixed sentences, trained per person and per ear, not free dictation, and not yet tested on other people.

## 星数曲线

```mermaid
xychart-beta
    title "Spiro-12/silent-speech 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-17 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9e42bec43253` · [字段定义](../../DATASET.md)*
