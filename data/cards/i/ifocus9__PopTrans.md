# ifocus9/PopTrans

⭐ 216 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ifocus9/PopTrans) · 个人维护 · 中文 README

**Windows 本地离线划词/截图翻译工具，文本不出本机**

基于 Go + Wails + llama.cpp 的 Windows 桌面应用，本地运行腾讯 Hy-MT3-1.8B-GGUF 模型提供划词翻译、截图 OCR 翻译与固定区域实时监控翻译，支持 38 种目标语言、自定义术语表与翻译风格预设。AI 引擎打包为独立 exe，免装 Python/Ollama/CUDA Toolkit，支持 GPU/CPU 推理与显存异常自动降级。另在本地端口提供 OpenAI 兼容接口，可接入沉浸式翻译、PDFMathTranslate、Pot、Zotero 等工具。仅支持 Windows 10/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 Hy-MT3-1.8B-GGUF（约 1.26GB），断网可用
- 内置 RapidOCR 离线截图识别与固定区域实时监控翻译
- 监听 127.0.0.1 提供 OpenAI 兼容 /v1/chat/completions 接口
- GPU (CUDA/Vulkan) 与 CPU 推理，显存异常自动降级

## 适用场景

- 在无网或注重隐私环境下划词翻译外文内容
- 离线识别并翻译截图、PDF 或字幕区域文字
- 作为本地免费翻译 API 驱动沉浸式翻译等工具

## 场景标签

`模型网关` `OCR` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Windows 100% 本地离线 AI 翻译与截图 OCR 中枢**
> L14: 基于 Go + Wails + llama.cpp 运行腾讯 **Hy-MT3-1.8B**，**免装 Python / Ollama、无 API 费用、GPU/CPU 双加速**，同时内置 **OpenAI 兼容本地接口**，可
> L21: - **🚀 划词翻译 + 离线截图 OCR + 实时监控**：全局快捷键一键捕获选中文本、框选截图或**固定区域实时监控翻译**（字幕/游戏/漫画，双阶段画面+文本变化防抖），内置多倍率（1.0× / 1.5× / 2.0×）Ra

## 星数曲线

```mermaid
xychart-beta
    title "ifocus9/PopTrans 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 214 --> 217
    line [215, 216, 216]
```

2026-12-31 215 → 2027-01-02 216（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `f63e5c1e0c1c` · [字段定义](../../DATASET.md)*
