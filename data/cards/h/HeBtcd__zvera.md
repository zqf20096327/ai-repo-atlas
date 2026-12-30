# HeBtcd/zvera

⭐ 4 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/HeBtcd/zvera) · 个人维护

**Windows 选中即译桌面工具，含 OCR 与本地/云 LLM 翻译**

纯 Rust 编写的 Windows 原生工具：对选中文本即时翻译、WinRT 屏幕截图 OCR、就地改写，覆盖在零焦点 stealing 的 WGSL liquid glass 悬浮层上（无 WebView）。内置 58,150 条 ECDICT 离线词典；LLM 侧开箱用免费 GTX 兜底，可配置流式 OpenAI 兼容 API、Ollama、llama-server 与自定义 HTTP JSON。支持快捷键翻译、深译、OCR 透镜、SAPI 语音朗读，通过 cargo 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 58,150 条 ECDICT 离线词条，嵌入体积 1.45 MB
- 支持 Ollama、llama-server、OpenAI 兼容 API 等本地/云 LLM，并有零 API key 兜底
- WinRT 常驻 OCR 配合帧哈希门控，空闲 GPU 占用为 0%
- 零焦点 WGSL liquid glass 悬浮层，无 WebView

## 适用场景

- 选中英文文本后按快捷键即时翻译为中文
- 对屏幕上的图片区域做 OCR 并翻译
- 无需 API key 的纯离线词典查询
- 用本地 Ollama/llama-server 做深度翻译而不上云

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L1: zvera — native Windows Rust selection translator with liquid glass overlay
> L8: - **Zero-key & local/cloud LLMs**: Free GTX fallback out of the box, streaming OpenAI-compatible APIs, Ollama, `llam


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `61c0d6b669b8` · [字段定义](../../DATASET.md)*
