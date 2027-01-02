# sahilprasad-sudo/SproutUp-Indian-Pantry-App

⭐ 17 · Swift · 推送 2026-12-29 · [GitHub](https://github.com/sahilprasad-sudo/SproutUp-Indian-Pantry-App) · [官网](https://apps.apple.com/us/app/sproutup/id6834938763) · 个人维护

**面向印度家庭的 AI iOS 厨房与储物清单应用**

SwiftUI 原生 iOS 应用，面向印度家庭：以对话方式输入 Hinglish 采购清单、拍照识别手写杂货单或冰箱内容，由 AI 生成并整理储物清单。当前仓库包含应用外壳、SwiftData/Observation 状态层和 AI 提示链层（LLMProvider 枚举、ChatModel 协议、JSON 输出解析），支持 Gemini 或 OpenAI 可切换；认证与同步用 Firebase Auth 与 Firestore。要求 iOS 18.6+，通过 Xcode 与 SPM 构建，API key 以 .env 配置。多数完整功能（菜转清单、语音输入、社交动态）处于规划状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Hinglish 自然语言清单解析为带数量、分类、emoji 的结构化条目
- 统一 ChatModel 协议下可切换 Gemini 或 OpenAI（gpt-4o-mini）
- Firebase Auth 与 Cloud Firestore 云同步及应用内账号/数据删除
- 自定义 LangChain 风格提示链，含 typed JSON 输出解析

## 适用场景

- 用 Hinglish 打字或语音生成家庭采购清单
- 拍手写杂货单或冰箱照片自动建储物清单
- 按现有库存获得可做的菜品建议
- 家庭共享清单与社交做菜动态

## 场景标签

`AI 助手` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L3: **AI-powered kitchen, pantry, and social cooking app for Indian households, built natively for iOS.**
> L18: - **AI Prompt-Chaining Layer (`Sprout/AI/`):**
> L47: |AI|OpenAI (`gpt-4o-mini`) and Gemini via a custom LangChain-style chain|

## 星数曲线

```mermaid
xychart-beta
    title "sahilprasad-sudo/SproutUp-Indian-Pantry-App 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 16
    line [12, 14, 15, 15]
```

2026-12-30 12 → 2027-01-02 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `922044dd41ae` · [字段定义](../../DATASET.md)*
