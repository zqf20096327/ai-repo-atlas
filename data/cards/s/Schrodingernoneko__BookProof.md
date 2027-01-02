# Schrodingernoneko/BookProof

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Schrodingernoneko/BookProof) · 个人维护 · 中文 README

**面向读者的竖排中日扫描书 OCR 校对与翻译工具**

针对竖排繁体中文与日文影印书的桌面工具（Windows x64）：调用 NDLOCR-Lite 与 Tesseract 竖排模型完成 OCR 与版面分析，再用本地或云端 LLM 校订识别结果、翻译全书，导出原书影像与横排译文并排的对照 PDF。支持术语 CSV 约定译法、异体字提醒、低置信度字符的本地视觉模型复核、截图翻译与日漫对白合并模式。默认走本机模型（LM Studio），可切换 DeepSeek/OpenAI API；原创代码 AGPL v3.0、文档 CC BY 4.0。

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

- 整合 NDLOCR-Lite 2.0 与 Tesseract chi_tra_vert 竖排识别模型
- AI 校订低置信度字时由本地视觉模型对照原图判断，修改以黄色标出且不印入 PDF
- 术语 CSV 指定译法、保留原书用字，译文章号对不上时提示复核
- 横竖排互转、截图翻译与日漫对白合并模式

## 适用场景

- 在电脑上阅读并摘录竖排繁体中文或日文扫描书
- 把竖排日文旧书翻译成横排中文对照本
- 只想打印译文时导出仅译文 PDF
- 给日漫截图做按对白气泡合并的翻译

## 场景标签

`OCR` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L16: 日本国立国会图书馆的 NDLOCR-Lite 已经能够识别竖排日语文字，分析版面与阅读顺序，并把扫描影像转换为可编辑的文字。对于竖排繁体中文，则使用 Tesseract OCR 的繁体中文竖排识别模型（`chi_tra_vert`
> L18: 书校调用它们完成基础识别，在此基础上用 AI 模型校订原文、翻译全书，再由书校把原书影像和译文排成对照本。
> L32: 2. 打开 PDF，选原文方向和页码。只做 OCR 可以直接开始。要校对或翻译，先在 LM Studio 加载模型、启动本地服务，再到书校连接模型，勾选「启用 AI」。

## 星数曲线

```mermaid
xychart-beta
    title "Schrodingernoneko/BookProof 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `335023262810` · [字段定义](../../DATASET.md)*
