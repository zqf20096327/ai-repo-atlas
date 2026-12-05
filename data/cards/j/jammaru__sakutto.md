# jammaru/sakutto

⭐ 325 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/jammaru/sakutto) · [官网](https://chrome.google.com/webstore/detail/mhlbjjijfkoghmcjndgdimhdlfkhadfl) · 个人维护

**面向浏览器用户的本地 LLM 翻译扩展：页面/PDF/字幕全程本机翻译**

非官方的 Chrome 与 Firefox 扩展，默认引擎为 PLaMo 3 Translate，通过固定版本的 wllama 构建运行在 WebGPU 或 CPU 上，翻译全程在设备端完成。功能覆盖整页与选区翻译、输入框实时改写、布局保持式 PDF 阅读器、扫描件与图片的端侧 OCR（PP-OCRv6）、YouTube/X 视频字幕覆盖翻译、全局与分站术语表（CSV 导入导出）以及 Easy Japanese 目标。模型从 Hugging Face 下载并以 SHA-256 校验，无账号、无遥测；Chrome 上另有 11 个目标语言由 Chrome 内置翻译器处理。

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

- PLaMo 3 Translate 支持 53 种语言双向翻译，默认 0.8B 模型约 546 MB
- 布局保持式 PDF 翻译，扫描页用端侧 PP-OCRv6 识别
- 端侧运行：无账号、无广告、无遥测，模型下载后可离线使用
- 实验性支持指向本机 OpenAI 兼容服务器（mlx_lm.server/LM Studio/llama-server 类）

## 适用场景

- 在浏览器里整页翻译网页并保留排版
- 把英日文论文 PDF 逐页翻译成日文/英文
- 看 YouTube 或 X 视频时实时翻译字幕
- 写邮件时对草稿做本地改写，文本不出设备

## 场景标签

 · 领域:浏览器工具/机器翻译

## 证据(README 行号)

> L16: Sakutto is an unofficial Chrome and Firefox extension that translates web pages, PDFs (including scans), images, vi
> L24: - **Local-first by default.** Page text, selections, your glossary, and translations stay on your device. There is 
> L113: No. WebGPU is recommended for speed, and Sakutto uses it when the browser and GPU support it. If the GPU does not 

## 星数曲线

```mermaid
xychart-beta
    title "jammaru/sakutto 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 178 --> 338
    line [191, 218, 234, 238, 240, 252, 258, 264, 272, 275, 274, 279, 282, 284, 304, 307, 309, 312, 313, 316, 320, 325]
```

2026-11-10 191 → 2026-12-05 325（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f621da3fe2b1` · [字段定义](../../DATASET.md)*
