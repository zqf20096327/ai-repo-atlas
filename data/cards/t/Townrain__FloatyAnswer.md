# Townrain/FloatyAnswer

⭐ 24 · Kotlin · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Townrain/FloatyAnswer) · 个人维护 · 中文 README

**安卓悬浮窗截图识题与学习辅助工具**

面向 Android 10+ 的悬浮窗答题与复习工具：通过悬浮球采集题目（截屏/录制/多图/读屏与 Shizuku 四种模式），支持本地 OCR（ML Kit 中文模型）与多模态视觉模型，调用用户自行配置的大模型生成答案与解析，并支持卡内多轮追问与联网搜索。API Key 用 EncryptedSharedPreferences 本地加密保存，不经过中转服务器。基于上游 AIAnswerer-Android（已停更）Fork 持续维护，采用 AGPL-3.0 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种采集模式：截屏、录制并发作答、多图合并、Shizuku 读屏优先+静默截屏降级
- 本地 OCR（ML Kit 中文）与 VLM 直答两条识别路径
- API Key 本地加密保存，应用不收集遥测数据
- 五窗口悬浮交互，答案卡支持精简摘要与多轮追问

## 适用场景

- 刷题时悬浮球一键抓题获取答案与解析
- 整套试卷批量做题的连续翻页抓题
- 对长文本或多页阅读材料类题目合并上下文作答

## 场景标签

`OCR` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: FloatyAnswer 是一个本地可控的 Android 悬浮窗答题与复习工具（Android 10+）。通过屏幕边缘常驻的悬浮球采集题目，支持本地 OCR、多模态视觉模型（VLM）、无障碍读屏以及 **Shizuku 读屏优先
> L46: 1. **配置模型**：打开底部「模型 → 模型厂商」，开启任一厂商（如 DeepSeek 或自定义 OpenAI 兼容），填入 API Key，点「+ 添加模型」勾选并保存，再回主页选定语言模型（需要识图则同时选 VLM 模型）
> L91: |**AI 与工具层**|推理、VLM 直答与联网搜索|`api/OpenAIClient.kt` · `api/vision/` · `api/search/` · `models/`|

## 星数曲线

```mermaid
xychart-beta
    title "Townrain/FloatyAnswer 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 15 --> 25
    line [16, 17, 18, 19, 18, 20, 22, 24]
```

2026-12-01 16 → 2026-12-30 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `987be923baf9` · [字段定义](../../DATASET.md)*
