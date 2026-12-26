# enrell/animesubs

⭐ 11 · Rust · AGPL-3.0 · 推送 2026-11-09 · [GitHub](https://github.com/enrell/animesubs) · 个人维护

**桌面应用：用 LLM 提取、翻译并嵌入视频字幕**

基于 Tauri 的桌面应用（前端 Vue/TypeScript，后端 Rust），从视频中提取内嵌字幕轨，调用用户配置的 LLM 服务翻译，再通过 mkvmerge 或 ffmpeg 将译文字幕嵌入视频。支持 SRT/ASS/SSA/WebVTT 格式与编码自动检测，翻译时保留 ASS 样式，提供 6 种翻译风格与 OP/ED、歌词行等智能过滤。修改前自动备份原字幕，可随时还原。需要 PATH 中有 ffmpeg，嵌入 MKV 推荐 mkvmerge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 8 类 LLM 服务，含本地 Ollama/LM Studio/llama.cpp 端点
- 支持推理模型并保留 ASS 字幕格式与样式
- OP/ED 歌曲与台词行智能过滤，批量翻译可调并发与请求间隔
- 翻译字幕嵌回视频并自动移除重复轨、设为默认轨

## 适用场景

- 批量翻译动漫视频的内嵌字幕并封装回视频文件
- 用本地运行的 LLM 离线翻译字幕
- 保留 ASS 特效样式的前提下翻译字幕

## 场景标签

 · 领域:视频/字幕工具

## 证据(README 行号)

> L3: Desktop app to extract, translate and embed subtitles into videos.
> L17: ### Translation
> L18: - **Multiple LLM Providers**: OpenAI, Google Gemini, Ollama, LM Studio, llama.cpp, OpenRouter, NVIDIA NIM, MiniMax

## 星数曲线

```mermaid
xychart-beta
    title "enrell/animesubs 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `37d2a5e87949` · [字段定义](../../DATASET.md)*
