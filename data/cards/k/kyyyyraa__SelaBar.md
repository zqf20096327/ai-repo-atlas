# kyyyyraa/SelaBar

⭐ 6 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kyyyyraa/SelaBar) · [官网](https://github.com/kyyyyraa/SelaBar/releases/latest) · 个人维护

**Windows 桌面灵动岛/刘海小组件，带语音文本屏幕 AI 助手**

纯 Rust + Direct2D + Win32 API 实现的 Windows 10/11 灵动岛/刘海悬浮栏，无 WebView，体积约 14 MB。核心为屏幕顶部悬浮壳，提供媒体控制与实时歌词、剪贴板/文件暂存、日历与会议一键加入、通知中心等六个标签页；AI 部分包括聊天、语音输入（内置 Whisper 模型下载器）、屏幕截图问答、Edge TTS。AI 接入 Google Gemini、OpenAI 兼容端点与本地路由，支持自动回退；提供安装器与便携版，也可用 Rust 工具链从源码构建。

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

- Dynamic Island 与 Classic Notch 双样式，60 FPS Direct2D 渲染
- 内置 Whisper 模型下载器与 Edge Neural TTS（可选 CPU/CUDA 版本）
- 多 Provider AI 接入（Gemini、OpenAI 兼容端点、本地路由）与自动回退
- API 密钥经 Windows DPAPI 加密，本地命名管道通信

## 适用场景

- 在屏幕顶部集中管理媒体、通知、日历与文件暂存
- 通过快捷键发起语音对话或全屏截图向 AI 提问
- 用本地路由（如 Ollama）在离线环境运行 AI 功能

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L27: **SelaBar** is a lightweight (~14 MB), native Windows Dynamic Island & Dynamic Notch overlay with zero WebView over
> L76: ### 6. Multi-Provider AI (Auto-Fallback), Approval Card & Security

## 星数曲线

```mermaid
xychart-beta
    title "kyyyyraa/SelaBar 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-03 5 → 2026-12-11 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1f71f34f8602` · [字段定义](../../DATASET.md)*
