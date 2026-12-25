# rsamwilson2323-cloud/Sign-Language-Reader

⭐ 4 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rsamwilson2323-cloud/Sign-Language-Reader) · 个人维护

**实时识别 ASL 手势字母并转文字朗读的桌面工具**

基于 Python、OpenCV 与 MediaPipe 的实时计算机视觉应用：通过摄像头识别美国手语字母 A–Z 的手形，将手势转为文本并通过文本转语音朗读。首次运行自动创建虚拟环境、下载数据集并训练模型；提供个人教学模式，用自有手势样本补充训练并自动重训。限制：仅识别单个手形而非连续句子，J/Z 仅按手形识别。仅支持 Windows。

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

- 26 个 ASL 字母实时识别，手势转文本并语音朗读
- 个人教学模式：采集 5 秒样本后自动重训模型
- 支持图片与视频文件中的手势识别（--image/--video）
- 数据集约 66,800 个手部关键点样本（SignBridge/Kaggle）

## 适用场景

- 通过摄像头实时练习 ASL 字母手势
- 将图片或视频中的手语字母识别为文本
- 针对不同摄像头与手型定制个人手势模型

## 场景标签

`目标检测` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: ASL Sign Language Reader is a real-time computer vision application that recognizes American Sign Language alphabet 
> L13: - 🧠 **Machine Learning Model** – Uses MediaPipe hand landmarks and a trained classifier.

## 星数曲线

```mermaid
xychart-beta
    title "rsamwilson2323-cloud/Sign-Language-Reader 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bafbfdfcb09d` · [字段定义](../../DATASET.md)*
