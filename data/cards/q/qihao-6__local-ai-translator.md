# qihao-6/local-ai-translator

⭐ 4 · 推送 2026-12-20 · [GitHub](https://github.com/qihao-6/local-ai-translator) · [官网](https://chromewebstore.google.com/detail/pbekhadgdleijipeodikedbnkkinionb?utm_source=github&utm_medium=about&utm_campaign=reader_191_about_a) · 个人维护 · 中文 README

**面向消费者的 Chrome 离线双语翻译扩展，WebGPU 本地运行**

Chrome 桌面扩展，通过浏览器原生 WebGPU 与 MediaPipe LLM Inference 端侧运行 Google TranslateGemma 4B（int8 .task，约 3.90 GB），提供网页双语对照、语境划词、本地 PDF 双栏对照、视频双语字幕与输入框中文转英文。模型存于 OPFS 支持断点续传与断网使用，待译文本不经外部服务器。运行边界：仅限桌面 Chrome 130+ 且需支持 WebGPU 的设备；PDF 仅支持带文字层文件，不含扫描件 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MV3 + Offscreen Document + Dedicated Worker 架构避免推理阻塞渲染
- OPFS 持久化模型（SHA-256 校验、断点续传、重启免重下）
- 划词抢占与断点续译调度，按场景分设推理模板并支持自定义术语表
- 推理引擎与 WASM 运行时随扩展打包，零远程执行代码

## 适用场景

- 阅读英文网页时保留双语对照并可断网翻译
- 翻译本地文字层 PDF 并维护专业术语表
- 看英语视频时加载同步双语字幕
- 在输入框把中文草稿一键转成英文

## 场景标签

 · 领域:翻译/浏览器工具

## 证据(README 行号)

> L5: > 直接在桌面 Chrome 内通过 **WebGPU** 运行 **Google TranslateGemma 4B** 本地大模型：不买会员、不配 API Key、不限字数，待译文字不上传任何翻译服务器，就绪后断网照样翻。
> L26: - **MediaPipe LLM Inference（LiteRT Web）+ WebGPU**：推理引擎与 WASM 运行时全部随扩展本地打包（零远程执行代码），直接调用浏览器原生 WebGPU 驱动 **TranslateG
> L59: - 仅支持桌面版 Chrome 130+ 与支持 WebGPU 的设备（配备独立显卡可获得更流畅体验）。

## 星数曲线

```mermaid
xychart-beta
    title "qihao-6/local-ai-translator 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-28 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `63e1659463cc` · [字段定义](../../DATASET.md)*
