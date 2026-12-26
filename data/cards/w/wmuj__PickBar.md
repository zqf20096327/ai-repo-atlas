# wmuj/PickBar

⭐ 20 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wmuj/PickBar) · 个人维护 · 中文 README

**跨平台 AI 划词工具栏：划词翻译、截图识图与神经朗读**

基于 Tauri v2（Rust + 系统 WebView）构建的全局划词工具栏，提供划词翻译、Alt+S 截图识图/OCR、豆包原生 WebSocket 神经语音朗读、独立查词窗与本地生词本（支持 Anki TSV/Markdown 导出）。AI 通道内置三套：免 API Key 的豆包页内扫码直连、哔哩翻译免登录公共通道、以及可切换的 OpenAI 兼容 API（火山方舟/DeepSeek/OpenAI/Ollama）。Windows 与 macOS 提供预编译安装包，也可从源码构建；README 声明为非官方工具，与字节跳动、哔哩哔哩无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三套 AI 通道：豆包页内扫码直扫、哔哩翻译免登录、OpenAI 兼容 API 可切换
- 4K 零压缩截图识图与 OCR（Win GDI / macOS CGDisplay），支持识图翻译/提取文字/解释图片
- 豆包原生 WebSocket 神经语音，8 音色、32 条 LRU 缓存、离线回退系统语音
- 本地生词本自动去重记录，导出 Anki TSV / Markdown

## 适用场景

- 在浏览器、PDF、IDE 中选中文字即时翻译并真人发音
- 截图识别图片中的外文并翻译或提取文字
- 积累生词并导出到 Anki 做复习笔记
- 用自有 API Key（火山方舟/DeepSeek/Ollama）替代默认通道

## 场景标签

`语音合成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L33: - **内置三套 AI 通道**：免 API Key 的**豆包官方页内直扫**、免登录免 Key 的**哔哩翻译（B 站 Index-Translate，实验性公共通道）**，以及一键切换 **火山方舟 / DeepSeek /
> L71: - **豆包页内直扫（默认推荐）**：在设置页内嵌渲染官方二维码，捕获登录态（含 `HttpOnly` Cookie）落盘后**立即 `destroy()` 销毁临时 WebView**，释放 100% 网页内存；划词直连豆包桌面

## 星数曲线

```mermaid
xychart-beta
    title "wmuj/PickBar 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-26"]
    y-axis "stars" 7 --> 21
    line [8, 9, 16, 17, 20, 20]
```

2026-12-05 8 → 2026-12-26 20（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2a1d5efa40a6` · [字段定义](../../DATASET.md)*
