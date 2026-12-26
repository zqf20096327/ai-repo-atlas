# david-x3d/nomi

⭐ 10 · Kotlin · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/david-x3d/nomi) · 个人维护

**Android 营养日记应用：用文字/语音/拍照/条码记录饮食**

面向 Android 8+ 的 Jetpack Compose 营养记录应用，支持自然语言输入、拍照识别餐食与营养标签、条码扫描、整份菜单扫描提取菜品，并追踪热量、宏量/微量营养素、体重与连续打卡。AI 部分采用自带 API key 模式：默认 Exa 检索网络证据 + Gemini 生成结构化营养数据，也可换用 OpenRouter/OpenAI 等。数据本地保存，API key 经 Android Keystore 加密，支持 JSON 导出、Wear OS 手表端与 NFC 点对点分享。PolyForm 非商业许可，APK 经 GitHub Releases 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照识别餐食并依据盘中参照物估算克重，可编辑后录入
- 自带 API key 接入多家 AI 提供商（Exa+Gemini 默认，OpenRouter/OpenAI 等可选）
- 支持 Wear OS 手表端与 NFC 手机间免服务器分享日记
- 营养数据本地存储，API key 经 Android Keystore 加密

## 适用场景

- 日常记录饮食并追踪热量与宏量营养素
- 拍餐厅菜单后搜索并勾选多道菜品录入
- 在手表上语音快速记录一餐

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L19: > **Bring your own API key.** Nomi does not include hosted AI credits or a shared cloud account. AI-powered food re
> L38: - 📷 Recognize meals and nutrition labels from photos. Estimate food weights using plate size, cutlery and other vis
> L40: - 🔎 Research branded products and restaurant meals using configurable AI providers.

## 星数曲线

```mermaid
xychart-beta
    title "david-x3d/nomi 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8072657860ed` · [字段定义](../../DATASET.md)*
