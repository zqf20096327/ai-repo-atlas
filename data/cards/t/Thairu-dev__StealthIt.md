# Thairu-dev/StealthIt

⭐ 22 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Thairu-dev/StealthIt) · [官网](https://stealthit-web.vercel.app/) · 个人维护

**面向会议/面试的隐形桌面 AI 助手，防截屏检测**

基于 Electron/React/TypeScript 的 Windows 桌面悬浮助手，自称对任务栏、屏幕共享与录屏（Zoom/Teams/Meet/OBS）不可见（WDA_EXCLUDEFROMCAPTURE）。提供双通道实时语音转录（对话方+本人）、屏幕/区域截图的视觉分析、会议摘要与面试编码辅助，带全局热键与 HUD 面板。API 密钥经系统密钥存储本地加密，转录与日志默认留在本地。处于公开 Beta，提供 Windows 安装包与源码运行两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双通道转录（THEM/ME）支持 Deepgram、Groq/OpenAI Whisper、Gemini Audio 与本地离线 Whisper
- 接入 OpenAI、Anthropic Claude、Gemini、OpenRouter/自定义 OpenAI 兼容端点及 Ollama，带自动降级备援
- 隐身模式：任务栏隐藏、屏幕捕获排除、点击穿透模式
- 支持截取选定区域并自动裁剪，截图内存中处理、自身窗口不入截图

## 适用场景

- 线上会议中生成实时纪要与应答建议
- 技术面试/刷题时对屏幕代码做算法分析
- 销售通话中结合产品资料生成话术
- 离线环境下用本地 Whisper 做语音转写

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: **StealthIt** is a free, open-source **Cluely alternative** and invisible AI desktop assistant currently in **public
> L24: - **🎙️ Dual-Channel Live Audio (`THEM` + `ME`):** Supports **Deepgram Live**, **Groq Whisper** (free tier), **OpenA
> L25: - **🧠 Multi-Provider AI + Automatic Fallback:** Native support for **OpenAI**, **Anthropic Claude**, **Google Gemin

## 星数曲线

```mermaid
xychart-beta
    title "Thairu-dev/StealthIt 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-12-02 19 → 2026-12-31 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b037286afa55` · [字段定义](../../DATASET.md)*
