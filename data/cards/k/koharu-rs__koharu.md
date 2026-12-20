# koharu-rs/koharu

⭐ 7,104 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护 · 中文 README

**本地运行的漫画翻译桌面应用：检测、OCR、修补与翻译一体化**

用 Rust 编写的本地优先漫画翻译 GUI 应用，将目标检测、OCR、图像修补与 LLM 翻译组成流水线，读取 PNG/JPEG/WebP/AVIF/JPEG XL、压缩包与 PDF，支持日/中/韩/英文本识别。翻译可走本地 GGUF 模型或云 API（BYOK）；提供 Photoshop 风格的 GPU 画布工具、校对、多语言排版与 PSD/PDF 等多种导出格式。视觉模型与 LLM 均在本机运行以保持数据私密；带 MCP 服务器供 AI agent 调用。提供 Windows/macOS/Linux 发行版安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测、OCR、翻译、修补四阶段流水线，可按页/按项目选择性执行
- 本地 GGUF 推理与托管提供商（BYOK/订阅登录）双路径翻译
- 支持 CUDA、ROCm/HIP、Metal、Vulkan 四种 GPU 加速
- 提供 MCP 服务器，支持 agent 驱动的工作流

## 适用场景

- 把日文漫画批量翻译并渲染回图片导出
- 在离线/本地环境下处理漫画翻译以保护数据隐私
- 翻译后用画布工具清理、排版并导出分层 PSD

## 场景标签

`图像视频处理` `目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i
> L132: Download release builds from the releases page. Installation requirements and first launch vary by operating syste

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 6721 --> 7138
    line [6755, 6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6957, 6970, 6985, 6993, 7005, 7025, 7037, 7043, 7054, 7074, 7104]
```

2026-11-21 6,755 → 2026-12-20 7,104（+349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `62c75ce4fd32` · [字段定义](../../DATASET.md)*
