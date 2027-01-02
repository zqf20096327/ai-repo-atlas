# phanhieunghia353/manga-lens

⭐ 59 · Rust · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/phanhieunghia353/manga-lens) · 个人维护

**浏览器内本地翻译生肉漫画：检测、OCR、去字与翻译全在本机**

由 Windows 桌面应用（MangaLens.exe，Rust + Slint 构建）与浏览器扩展（Edge/Chrome/Firefox）组成的本地漫画翻译工具：网页上的漫画图交由本机应用做文本检测、OCR 识别、LaMa 背景修复去字，再用 GGUF 翻译模型生成译文并回贴到气泡原位。全部推理在本机运行，也可切换为向 OpenAI 风格 API 只发送文本。以便携 ZIP 分发，无需安装器与 Python 环境；OCR 模型目前仅支持日语识别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 检测→OCR→LaMa 去字重建→翻译回贴的四步本机流水线
- 翻译模型任意 GGUF 可选，或内置下载默认模型（5.6 GB）
- 支持 OpenAI/OpenRouter/DeepSeek/Ollama/LM Studio 等 OpenAI 风格 API，仅发送文本
- Vulkan/DirectML GPU 支持，便携 ZIP 免安装

## 适用场景

- 在浏览器里直接阅读日语原版漫画并即时翻译
- 离线本机处理漫画页，图片不出本机
- 手动修正文本区域后导出 PNG 成品页

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L15: Manga Lens is a small personal project with one simple goal: open a comic page in a language you can't read, click 
> L35: Two pieces work together: a **Windows app** (`MangaLens.exe`) that loads the models and keeps them in memory, and a
> L91: |Translation|Any single-file GGUF with a chat template. Default download: **Huihui Qwen3.5-9B abliterated Q4_K_M**,

## 星数曲线

```mermaid
xychart-beta
    title "phanhieunghia353/manga-lens 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 47 --> 60
    line [48, 58, 59, 59]
```

2026-12-28 48 → 2027-01-02 59（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3d848aa1f917` · [字段定义](../../DATASET.md)*
