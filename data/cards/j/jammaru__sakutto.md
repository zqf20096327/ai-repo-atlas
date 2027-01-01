# jammaru/sakutto

⭐ 350 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jammaru/sakutto) · [官网](https://chrome.google.com/webstore/detail/mhlbjjijfkoghmcjndgdimhdlfkhadfl) · 个人维护 · 中文 README

**浏览器翻译扩展：用本地 PLaMo 在设备上翻译网页/PDF/字幕**

非官方 Chrome/Firefox 扩展，在设备上完成翻译：整页替换或双语视图、选区弹出翻译、自研 PDF 阅读器逐页翻译并保留版式、扫描件与图片的设备端 OCR、YouTube/X 视频字幕浮层、输入框与专用文本页翻译。默认引擎为 PLaMo 3 Translate（0.8B Q4_K_M 约 546 MB），经 wllama 构建（WebGPU/CPU）运行，模型从 Hugging Face 下载并校验 SHA-256。PLaMo 覆盖 53 种语言双向翻译，Chrome 上另有 11 个目标语言使用浏览器内置翻译器。无账号、无广告、无遥测；支持全局与按站术语表（CSV 导入导出）和实验性的本地 OpenAI 兼容服务器选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整页/选区/PDF/视频字幕/输入文本的设备端翻译
- PP-OCRv6（WarpOCR）扫描件与图片 OCR，含屏幕区域翻译
- 全局与按站术语表，支持 CSV 导入导出
- 可接入本地 OpenAI 兼容服务器（Ollama/LM Studio 等，实验性）

## 适用场景

- 在浏览器中离线翻译网页与 PDF 论文
- 为 YouTube/X 视频显示翻译字幕
- 撰写邮件/消息时翻译输入内容（Gmail/Outlook 横幅）
- 把日语页面转为简单日语，服务可访问性与语言学习

## 场景标签

 · 领域:浏览器工具/机器翻译

## 证据(README 行号)

> L16: Sakutto is an unofficial Chrome and Firefox extension that translates web pages, PDFs (including scans), images, vi
> L18: For PLaMo's 53 languages, every translated line comes from PLaMo. On Chrome, Chrome's built-in translator is used o

## 星数曲线

```mermaid
xychart-beta
    title "jammaru/sakutto 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 310 --> 353
    line [313, 316, 320, 325, 327, 328, 330, 332, 337, 339, 340, 341, 342, 343, 345, 346, 348, 350, 350]
```

2026-12-02 313 → 2027-01-01 350（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `52c65ac77fe6` · [字段定义](../../DATASET.md)*
