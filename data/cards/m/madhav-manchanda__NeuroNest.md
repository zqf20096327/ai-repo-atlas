# madhav-manchanda/NeuroNest

⭐ 3 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/madhav-manchanda/NeuroNest) · 个人维护

**Android 本地优先的全局搜索与设备端 AI 文档问答应用**

面向 Android 用户聚合分散在应用、PDF、截图、邮件和书签中的信息，提供统一 Spotlight 搜索 deck、文档问答（结合 FTS4 索引、ML Kit OCR、量化的 all-MiniLM-L6-v2 嵌入与 DistilBERT SQuAD 抽取式答案）、Mind Space 收藏、票据结构化提取、提醒与自动发送功能。全部处理在本机完成，不上传云文档、无需 API key。安装走 GitHub Release APK，需 Android 8.0+；内置 ONNX 模型使 APK 体积增大，复杂扫描版式或加密 PDF 需手动录入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端文档问答：FTS4 + ML Kit OCR + MiniLM 嵌入 + DistilBERT 抽取式回答
- 从图片/PDF/文本/链接提取车票、机票等票据的结构化信息
- 本地优先：不上传云文档、无订阅、无需 API key
- Kotlin/Jetpack Compose 构建，GitHub Actions 自动发布签名 APK

## 适用场景

- 在手机上统一搜索应用、联系人、日历与文档
- 对本地 PDF/表格等文件用自然语言提问
- 导入车票机票图片自动整理为结构化卡片
- 设置带模板的提醒并通过辅助功能自动发送消息

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15: Modern phones scatter your life across dozens of apps, PDFs, screenshots, emails, and bookmarks. **NeuroNest** brin
> L22: |**On-Device AI Document Q&A**|Ask natural-language questions (e.g. *"my roll number"* or *"where does X train?"*) 

## 星数曲线

```mermaid
xychart-beta
    title "madhav-manchanda/NeuroNest 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `30de107b09ba` · [字段定义](../../DATASET.md)*
