# lars76/swift-f0

⭐ 207 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lars76/swift-f0) · 个人维护

**单声道音频音高检测库：CNN 快速输出 F0 与置信度**

基于 ONNX Runtime 的单声道音高（F0）检测 Python 库，使用仅 14 386 参数的卷积神经网络从频谱图逐帧读取音高，并给出置信度。支持 46.875 Hz–2093.75 Hz，单核 CPU 达 180 倍实时，流式模式需 176 ms 前瞻。提供文件检测、实时流、音符切分、CSV/MIDI 导出与绘图 API；硬依赖仅 numpy 和 onnxruntime，需 Python 3.8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 386 参数小型 CNN，单核 CPU 180 倍实时运行
- 逐帧输出音高、置信度与响度，流式模式 176 ms 前瞻
- 音符切分与 MIDI/CSV 导出、音高/钢琴卷帘绘图为可选功能
- 浏览器 Demo 在客户端用 ONNX Runtime Web 运行

## 适用场景

- 为语音或乐器录音提取逐帧音高轨迹
- 实时音频流中检测音高并输出音符
- 把音高检测结果导出为 CSV 或 MIDI 做后续处理

## 场景标签

 · 领域:音频/机器学习

## 证据(README 行号)

> L9: **SwiftF0** is a fast and accurate pitch detector for monophonic audio (one voice or instrument, not chords). A smal
> L11: In the Pitch Detection Benchmark, SwiftF0 has the highest pitch F1 of the 19 trackers tested, statistically tied wi
> L23: Requires Python 3.8 or newer. The only hard dependencies are numpy and onnxruntime.

## 星数曲线

```mermaid
xychart-beta
    title "lars76/swift-f0 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 200 --> 208
    line [201, 202, 203, 204, 205, 206, 207, 207]
```

2026-11-21 201 → 2026-12-20 207（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `712f38a0e558` · [字段定义](../../DATASET.md)*
