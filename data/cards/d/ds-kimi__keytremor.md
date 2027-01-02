# ds-kimi/keytremor

⭐ 831 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ds-kimi/keytremor) · 个人维护

**从 MacBook 运动传感器推断键盘输入的侧信道安全研究项目**

利用 Apple Silicon MacBook 内置加速度计与陀螺仪（800 Hz、无需权限）采集每次按键引起的机身振动，训练小型残差 CNN 识别按键，再用语言模型解码为文本；配合 HIDIdleTime 获取按键时机。仓库包含攻击实现、完整评估（单机型单打字者、leave-one-session-out 协议，字符恢复率 87.9%–93.0%）与若干防御方案，并以浏览器小游戏形式演示。模型需先用目标用户几分钟的打字数据训练，跨机型、跨人未测量。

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

- 从内置加速度计+陀螺仪 800 Hz 振动信号识别按键，无需麦克风/摄像头/键盘记录器
- 残差 CNN + 词对语言模型 + AdaBN 测试时自适应，字符恢复率提升至 93.0%
- 浏览器三步游戏：用户输入教学样本、10 秒在 Mac GPU 上训练、实时显示识别结果
- 附完整评估报告（confusion matrices、learning curves）与防御方案

## 适用场景

- 在自己 MacBook 上复现侧信道按键推断攻击并评估风险
- 研究运动传感器侧信道的检测与干扰防御
- 演示无权限传感器读取带来的隐私泄露场景

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: Apple Silicon MacBooks have an accelerometer and a gyroscope inside. On macOS 26 and macOS 27 any app can read them
> L52: A small residual network learns what each of your keys feels like from a few minutes of your typing. After that it 

## 星数曲线

```mermaid
xychart-beta
    title "ds-kimi/keytremor 星数(近 15 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 267 --> 881
    line [318, 541, 679, 722, 749, 769, 797, 804, 810, 815, 821, 825, 829, 830, 830]
```

2026-12-16 318 → 2027-01-02 830（+512）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a69122a4f9f1` · [字段定义](../../DATASET.md)*
