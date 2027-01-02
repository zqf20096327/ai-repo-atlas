# Izu117/Everyweeb

⭐ 15 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Izu117/Everyweeb) · 个人维护

**面向 NVIDIA GPU 用户的本地漫画翻译工具，浏览器内实时翻译**

完全本地运行的日文/中文漫画翻译工具，由 Windows 托盘程序、本地服务、MV3 浏览器扩展和文件夹批处理 CLI 组成。流程为 RT-DETR-v2 检测气泡、Hayai OCR 识别文本、白底气泡擦除与 LaMa 修补、本地 LLM 翻译并排字回填。翻译在 127.0.0.1 回环内完成，不调用云 API、不需 API key。内置 llama-server，也可指向 Ollama 或 LM Studio。支持 8 种目标语言、Study Mode 悬停查看原文，并按 GPU 架构和显存自动选择性能配置。仅支持 Windows 10/11 与 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测、OCR、修补、翻译全流程在 127.0.0.1 本地完成，零云上传与 API key
- 内置 llama-server，亦可连接本机 Ollama 或 LM Studio 端点
- 按 GPU 架构（sm_61 至 sm_120）与显存自动选择 PyTorch CUDA wheel、精度与 llama.cpp 后端
- MV3 扩展支持 5 页预取、后台整话翻译、章节词汇表与 Alt+V 切换

## 适用场景

- 在 Chrome/Edge/Brave 中实时阅读翻译后的日文或中文漫画
- 批量离线翻译整个章节文件夹并输出 PNG
- 配合 Yomitan 悬停查看原文进行日语学习

## 场景标签

`OCR` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: **100% Local Live Manga Translator for NVIDIA GTX & RTX GPUs** — read Japanese and Chinese manga directly in Chrome,
> L53: - **100% Local & Private**: Every OCR, inpainting, and LLM step runs strictly on `127.0.0.1` (loopback-only). Zero 
> L57: - **GTX & RTX Auto-Profiles**: Automatically detects your NVIDIA GPU architecture (`sm_61` Pascal through `sm_120` 

## 星数曲线

```mermaid
xychart-beta
    title "Izu117/Everyweeb 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 16
    line [6, 9, 12, 13, 14, 15, 15]
```

2026-12-09 6 → 2027-01-02 15（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8d219491751b` · [字段定义](../../DATASET.md)*
