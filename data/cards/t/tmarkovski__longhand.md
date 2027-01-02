# tmarkovski/longhand

⭐ 12 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/tmarkovski/longhand) · [官网](http://trylonghand.com) · 个人维护

**面向 Web/移动端的神经手写生成 SDK：文字转笔迹矢量**

输入文本由神经笔迹模型在客户端逐步生成笔迹，导出为动画 SVG、GIF、视频或笔迹 JSON 等矢量格式。含两个推理引擎：ink-graves 移植 Graves (2013) 手写 RNN（三 LSTM、约 360 万参数），ink-calligrapher 移植 calligrapher.ai 浏览器引擎；ink-render 提供平滑、笔宽与导出层。以 TypeScript npm 包、SwiftPM 与 Kotlin/JVM 包发布，权重随包附带，无生成后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两个客户端推理引擎，均为现有工作的仅推理移植并以黄金测试对齐
- 导出动画 SVG、GIF、视频与原始笔迹 JSON
- SwiftPM 与 Kotlin/JVM（含 Jetpack Compose 示例）跨平台包
- int8 量化权重随包附带，含烘焙样式初始状态

## 适用场景

- 在网页应用中把文字实时写成手写动画
- 导出手写笔迹为矢量/动画文件用于创作
- 在 iOS/Android 应用中嵌入手写生成能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Type text, watch it written by a neural pen, and take the writing with you as
> L17: - `ink-graves` ports the Graves (2013) handwriting RNN (three LSTMs,
> L50: npm install github:tmarkovski/longhand   # or pnpm; TS source + weights

## 星数曲线

```mermaid
xychart-beta
    title "tmarkovski/longhand 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-24", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-03 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `834a068e07fe` · [字段定义](../../DATASET.md)*
