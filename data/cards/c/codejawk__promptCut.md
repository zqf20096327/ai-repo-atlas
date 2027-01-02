# codejawk/promptCut

⭐ 6 · Kotlin · 推送 2026-11-16 · [GitHub](https://github.com/codejawk/promptCut) · 个人维护

**安卓上的自然语言视频剪辑应用：AI 出剪辑方案，手机本地渲染**

面向 Android 10+ 的 Kotlin/Jetpack Compose 视频剪辑应用：用户选择素材后输入自然语言需求，应用在本地分析素材（镜头切换、人脸微笑、物体、模糊/抖动、语音），将片段与请求发给 Gemini 或 Groq 模型生成 JSON 剪辑计划，再由 Media3 Transformer 用手机硬件编码器在设备端渲染，并对输出做自检与自动修复。无云端渲染、无水印。用户自带免费 API key，密钥用 Android Keystore 加密存储在本地。需 Android Studio 或 JDK 17 自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成 JSON 剪辑计划，应用侧校验与修复，支持对话式继续修改
- Media3 Transformer 设备端渲染，输出最高 10 分钟，无水印
- 本地素材分析（ML Kit）与配乐合成/BPM 检测/语音闪避
- 密钥 Android Keystore 加密、导出失败自动切换逐镜头安全模式

## 适用场景

- 把旅行/活动素材快速剪成 30 秒短视频
- 不用云服务在手机上完成 9:16/16:9/1:1 成片
- 通过对话逐步调整成片节奏、配乐与转场

## 场景标签

`视频生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: Pick your clips, type something like *"make a 30-second reel of the best moments"*, and PromptCut:
> L20: 2. **Asks a free AI model** (Google Gemini or Groq, using your own free key) for an *edit plan*: which parts to
> L22: 3. **Renders the video on the device** with Media3 Transformer and the phone's hardware encoder.

## 星数曲线

```mermaid
xychart-beta
    title "codejawk/promptCut 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-20 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `698c04cba619` · [字段定义](../../DATASET.md)*
