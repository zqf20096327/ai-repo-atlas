# Tiny-Prism-Labs/bird-sound-classifier-on-the-edge

⭐ 14 · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Tiny-Prism-Labs/bird-sound-classifier-on-the-edge) · [官网](https://tiny-prism-labs.github.io/bird-sound-classifier-on-the-edge/) · 个人维护

**在 Arduino Nano 33 BLE Sense 上识别鸟鸣的 TinyML 分类器**

基于 Edge Impulse 框架构建并部署到 Arduino Nano 33 BLE Sense 的鸟鸣分类项目：通过板载麦克风持续采集音频，用 MFE 信号处理块加 Keras 神经网络将鸟鸣分类为训练过的鸟种，无鸟鸣时归为背景噪声标签。训练数据取自 Xeno-Canto 鸟声数据库，经 Audacity 预处理与加噪扩充。提供多个版本的 Edge Impulse 公开项目（4/5/6 种鸟，准确率 88%-94%），部署方式为从 Edge Impulse 导出 Arduino 库并在 Arduino IDE 中加载示例运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Cortex-M4 微控制器上持续监听并实时分类鸟鸣
- 训练数据来自 Xeno-Canto，含背景噪声标签以区分无声段
- 提供 4/5/6 鸟种多个版本的 Edge Impulse 公开项目
- 导出 Arduino 库并附带 static_buffer 示例应用

## 适用场景

- 在自家院子持续监听并记录出现的鸟种
- 观察鸟类鸣叫的栖息地与活动模式
- 作为 Edge Impulse 音频分类的入门练习项目

## 场景标签

 · 领域:嵌入式机器学习/生态监测

## 证据(README 行号)

> L23:  The project attempts to recognize different bird calls by continuously listening to the audio through the on board
> L37: Edge Impulse fully supports the Arduino Nano 33 BLE Sense, a compact development board containing a Cortex-M4 micro

## 星数曲线

```mermaid
xychart-beta
    title "Tiny-Prism-Labs/bird-sound-classifier-on-the-edge 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-10 14 → 2026-12-12 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `45a16893876b` · [字段定义](../../DATASET.md)*
