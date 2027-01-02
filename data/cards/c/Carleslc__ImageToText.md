# Carleslc/ImageToText

⭐ 80 · Python · 推送 2026-12-20 · [GitHub](https://github.com/Carleslc/ImageToText) · [官网](https://carleslc.me/ImageToText) · 个人维护

**命令行图片文字识别（OCR）工具，调用 Google Cloud Vision API**

基于 Python 的 CLI 工具 img2txt，将本地文件、网页 URL 或 Google Cloud Storage 对象提交给 Google Cloud Vision API，返回识别出的文本；支持指定语言提示、密集文档（--document）模式、手写体识别，并可输出带词级/段落级置信度的完整描述。使用前需创建 GCP 项目、启用 Cloud Vision API 并配置服务账号 JSON 凭据；API 每月 1,000 次请求免费，超出按配额计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地文件、URL 与 gs:// Cloud Storage 三种图片来源
- --full 模式输出词级、段落级与 Block 级置信度
- 支持 --document 密集文档模式与 --languages 语言提示
- 支持手写体识别并可按置信度阈值过滤

## 适用场景

- 批量提取图片中的文字内容
- 识别西班牙语等多语言印刷文档
- 从 Google Cloud Storage 中的样本图片提取文本
- 识别手写笔记并查看各词置信度

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: OCR (*Optical Character Recognition*) with Google's AI technology (Cloud Vision API).
> L5: The Vision API can detect and extract text from images.
> L39:  Pricing is based on Google Cloud Vision API quota: *1,000 requests/month free*

## 星数曲线

```mermaid
xychart-beta
    title "Carleslc/ImageToText 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 79 --> 82
    line [81, 80, 80]
```

2026-12-04 81 → 2027-01-02 80（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a2e6b3759234` · [字段定义](../../DATASET.md)*
