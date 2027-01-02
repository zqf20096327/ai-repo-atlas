# tajirhas9/pdf2epub-ai

⭐ 417 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/tajirhas9/pdf2epub-ai) · 个人维护

**把数字版或扫描版 PDF 转成重排版 EPUB3 的转换工具**

面向普通用户的 PDF→EPUB 3 转换器：先用确定性视觉工具做版面检测与 OCR，可选接任意 OpenAI 兼容视觉 LLM 逐页比对原图并返回校正操作（不直接写标记）。处理跨页图拼接、混排文字、页眉页脚剥离、隐藏 OCR 层失效等场景；支持浏览器界面与 CLI 两种方式，逐页保存进度可断点续转，用 epubcheck 校验输出。许可证为 PolyForm Noncommercial，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器应用与可脚本化 CLI 两种使用方式
- 硬件感知 OCR：NVIDIA CUDA 版 PaddleOCR / Apple Vision（Neural Engine）/ CPU
- 可选 AI 页面审校：llama.cpp、LM Studio、Ollama、OpenAI、Gemini 等 OpenAI 兼容端点
- 逐页保存进度，可断点续转；输出经 epubcheck 校验

## 适用场景

- 把扫描版旧书转换成手机/电纸书上可重排的 EPUB
- OCR 质量差的 PDF 借助视觉 LLM 审校修正识别错误
- 处理含跨页大图或中英/阿拉伯文混排的图书

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  Turn any PDF, digital or scanned, into a clean, reflowable EPUB&nbsp;3.
> L22: Convert PDFs (born-digital or scanned) into **reflowable EPUB 3** books that read well on a phone,
> L43: - **Optional AI page review** — any OpenAI-compatible vision model (llama.cpp, LM Studio, Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "tajirhas9/pdf2epub-ai 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 458
    line [3, 84, 167, 291, 315, 339, 351, 355, 364, 372, 384, 387, 392, 394, 395, 397, 399, 401, 404, 408, 409, 414, 417, 417]
```

2026-11-26 3 → 2027-01-02 417（+414）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5f6345336b7a` · [字段定义](../../DATASET.md)*
