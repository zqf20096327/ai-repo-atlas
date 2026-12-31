# TheHolyOneZ/ZyntaxAI

⭐ 16 · Rust · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/TheHolyOneZ/ZyntaxAI) · [官网](https://zsync.eu/zyntaxai/) · 个人维护

**全桌面任意应用中一键热键纠错/改写/翻译文本**

基于 Tauri 2（Rust + TypeScript）的桌面工具：在任意应用中选中文本、按下全局热键，通过所选 AI 提供方完成语法纠错、按人设改写或翻译，先以词级 diff 浮层预览再由用户确认应用。支持 Google Gemini、任意 OpenAI 兼容端点与本地 Ollama 三类提供方，API 密钥存于系统密钥链并提供 AES-256-GCM 加密回退。提供 Windows/Linux/macOS 安装包，Wayland 下部分功能依赖 ydotool 或 wtype，macOS 构建未经真机验证。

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

- 全局热键触发，浮层词级 diff 预览后确认应用
- 三类提供方：Gemini、OpenAI 兼容端点、本地 Ollama 离线运行
- 5 个内置人设与自定义人设，13 种内置目标语言及翻译
- API 密钥存入 OS 密钥链，无密钥链时 AES-256-GCM 加密文件

## 适用场景

- 在编辑器、浏览器、聊天窗口中一键修正选中文本
- 全离线环境下用本地模型处理文本、内容不出本机
- 纠正的同时把文本翻译成指定语言
- 按不同客户或场景切换写作人设风格

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Correct, rewrite and translate text anywhere on your desktop — with one hotkey.**
> L130: |**Google Gemini**|Yes|A free tier is available and is enough for everyday use|
> L132: |**Ollama**|No|Runs entirely on your machine. No key, no network, and your text never leaves the computer|

## 星数曲线

```mermaid
xychart-beta
    title "TheHolyOneZ/ZyntaxAI 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-31"]
    y-axis "stars" 10 --> 17
    line [11, 12, 13, 14, 15, 16, 16]
```

2026-12-02 11 → 2026-12-31 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `d05d02bcbee1` · [字段定义](../../DATASET.md)*
