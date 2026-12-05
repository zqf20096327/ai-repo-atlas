# jammaru/sakutto

⭐ 325 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/jammaru/sakutto) · [官网](https://chrome.google.com/webstore/detail/mhlbjjijfkoghmcjndgdimhdlfkhadfl) · 个人维护

**本地 PLaMo 模型驱动的浏览器翻译扩展，全程设备端运行**

非官方 Chrome/Firefox 扩展，在设备端翻译网页、选中文本、PDF（含扫描件）、图片、视频字幕与用户输入的文字。默认引擎为 PLaMo 3 Translate，通过固定版本的 wllama 构建在 WebGPU 或 CPU 上运行，模型从 Hugging Face 一次性下载（0.8B Q4_K_M 约 546 MB）并支持离线使用。功能包括保留版式的 PDF 阅读器翻译、PP-OCRv6 设备端 OCR、Gmail/Outlook 邮件翻译横幅、全局与按站点术语表（CSV 导入导出）、Easy Japanese 目标语言。无账户、无广告、无遥测；Chrome 对 PLaMo 覆盖之外的 11 个目标语言回退到 Chrome 内置翻译器。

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

- PLaMo 3 Translate 支持 53 种语言双向翻译，全程设备端运行且可离线
- PDF 翻译保留栏位、表格与图注版式，扫描页用设备端 PP-OCRv6 识别
- 全局与按站点术语表，单表最多 5,000 词条，可 CSV 导入导出
- 实验性支持指向本地 OpenAI 兼容服务器（mlx_lm.server/LM Studio 等）

## 适用场景

- 在浏览器里整页翻译外文网页而不把文本发送到服务器
- 翻译英文论文 PDF 并保留双栏与表格版式
- 翻译 YouTube/X 视频字幕并叠加显示
- 撰写邮件或文本框内容时实时替换为译文

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L16: Sakutto is an unofficial Chrome and Firefox extension that translates web pages, PDFs (including scans), images, vi
> L113: No. WebGPU is recommended for speed, and Sakutto uses it when the browser and GPU support it. If the GPU does not 
> L117: The default 0.8B Q4_K_M model is about **546 MB**. The standard OCR detector/recognizer bundle is **22.9 MB**, and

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `ae947f699796` · [字段定义](../../DATASET.md)*
