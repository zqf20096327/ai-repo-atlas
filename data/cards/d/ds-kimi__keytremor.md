# ds-kimi/keytremor

⭐ 804 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ds-kimi/keytremor) · 个人维护

**安全研究演示：用 MacBook 内置运动传感器读取击键内容**

读取 Apple Silicon MacBook 内置加速度计与陀螺仪（800 Hz、无需权限提示）的振动信号，用小型残差 CNN 从每次按键约 130 ms 的振动中识别按键，再经语言模型解码成词；击键时机可经 macOS 的 HIDIdleTime 计数器获取。仓库包含浏览器游戏（3 分钟输入训练、约 10 秒 GPU 训练）、完整评估报告（留一会话外推，发布时 87.9% 字符恢复率，更新后 93.0%）与若干防御讨论。全部本地运行，数据不上传。作者声明为单机单人的概念验证。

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

- 从内置加速度计+陀螺仪的振动识别按键，无需麦克风/摄像头/键盘记录器
- 残差 CNN + 词对语言模型 + AdaBN 测试时自适应，未见过会话上字符恢复 93.0%
- 浏览器游戏形式：用户键入约 3-15 分钟即可在本机训练个性化模型
- 附完整评估（混淆矩阵、学习曲线、逐表面数据）与防御讨论

## 适用场景

- 在 Apple Silicon MacBook 上复现运动传感器侧信道击键推断攻击
- 安全研究中评估该攻击的可检测性与防御手段
- 验证 macOS 26/27 传感器读取与 HIDIdleTime 是否仍无需权限

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: keytremor reads what you type on a MacBook from the laptop's built-in motion sensor.
> L11: Apple Silicon MacBooks have an accelerometer and a gyroscope inside. On macOS 26 and macOS 27 any app can read them
> L49: A small residual network learns what each of your keys feels like from a few minutes of your typing. After that it 

## 星数曲线

```mermaid
xychart-beta
    title "ds-kimi/keytremor 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 270 --> 852
    line [318, 541, 679, 722, 749, 769, 797, 804]
```

2026-12-16 318 → 2026-12-23 804（+486）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `53f72547577d` · [字段定义](../../DATASET.md)*
