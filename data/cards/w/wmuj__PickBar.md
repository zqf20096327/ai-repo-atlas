# wmuj/PickBar

⭐ 20 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/wmuj/PickBar) · 个人维护 · 中文 README

**桌面用户的轻量 AI 划词翻译与截图识图工具栏**

基于 Tauri v2（Rust + 系统 WebView）构建的跨平台划词工具：全局划词翻译、4K 截图识图/OCR、豆包云端神经语音朗读、独立输入查词与本地生词本（Anki TSV 导出）。AI 能力经由豆包页内扫码登录直连，无需自备 API Key，也可切换 OpenAI 兼容 API（火山方舟/DeepSeek/Ollama）。登录后销毁临时 WebView，数据仅存本机。Windows/macOS 提供预编译包（2.27 MB / 3.44 MB），源码构建需 Node.js 22+、pnpm、Rust 1.89+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局划词翻译：UI Automation/AX 取词，不抢焦点、剪贴板全格式快照保护
- 4K 零压缩 BMP 截图直连豆包多模态接口，支持识图翻译/OCR/解释与多轮追问
- 豆包原生 WebSocket 神经语音，8 音色，未登录自动回退系统语音
- 本地生词本（300 条去重历史，星标不淘汰），可导出 Anki TSV/Markdown

## 适用场景

- 阅读英文网页/PDF 时选中文字即时翻译并朗读
- 截取图表或图片提取文字并翻译
- 积累生词并导出到 Anki 复习
- 在游戏中或特定应用屏蔽划词弹窗

## 场景标签

`语音合成` `OCR` `多模态` · 领域:内容生成

## 证据(README 行号)

> L30: **轻划 · PickBar** 基于 **Tauri v2（Rust 原生底层 + 系统自带 WebView）** 从零构建，只专注一件事——**把全局划词、截图识图、云端神经朗读与独立查词做到极致轻、极致快、开箱即用**：
> L33: - **既支持免 API Key 的豆包官方页内直扫**，也支持一键切换 **火山方舟 / DeepSeek / OpenAI / 本地 Ollama**；

## 星数曲线

```mermaid
xychart-beta
    title "wmuj/PickBar 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 7 --> 21
    line [8, 9, 16, 17, 20, 20]
```

2026-12-05 8 → 2026-12-21 20（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7ef73ed65791` · [字段定义](../../DATASET.md)*
