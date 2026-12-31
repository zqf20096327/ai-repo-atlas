# phanhieunghia353/manga-lens

⭐ 58 · Rust · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/phanhieunghia353/manga-lens) · 个人维护

**在浏览器内读生肉漫画并在本机完成翻译的桌面应用+扩展**

由 Windows 桌面应用（MangaLens.exe）与浏览器扩展（Edge/Chrome/Firefox）组成：扩展捕获网页上的漫画图，应用在本机完成文本检测、OCR、LaMa 背景修复与翻译，再把译文绘回原图位置。翻译模型支持任意带 chat template 的 GGUF 文件（内置 llama.cpp），或接入 OpenAI 风格 API（仅发送文本）。以便携 ZIP 分发，无需安装器与 Python/PyTorch/CUDA；默认 OCR 仅支持日语原文，译文支持 9 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 文本检测→OCR→LaMa 去字→翻译→回绘的全流程本机执行
- 支持任意 GGUF 翻译模型或 OpenAI/OpenRouter/DeepSeek/Ollama/LM Studio 端点
- GPU 通过 Vulkan 与 DirectML 运行，含 CPU 回退
- 文本区域手动编辑、PNG 导出与结果缓存

## 适用场景

- 在浏览器里直接阅读日语生肉漫画并实时翻译
- 离线/本地环境下不把图片上传到服务器地翻译漫画
- 接入自己的 API key 或本地 GGUF 模型控制翻译方式

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: Manga Lens is a small personal project with one simple goal: open a comic page in a language you can't read, click 
> L90: |Translation|Any single-file GGUF with a chat template. Default download: **Huihui Qwen3.5-9B abliterated Q4_K_M**,

## 星数曲线

```mermaid
xychart-beta
    title "phanhieunghia353/manga-lens 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 47 --> 59
    line [48, 58, 58]
```

2026-12-28 48 → 2026-12-31 58（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0b66c0a59644` · [字段定义](../../DATASET.md)*
