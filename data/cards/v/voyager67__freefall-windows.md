# voyager67/freefall-windows

⭐ 32 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/voyager67/freefall-windows) · [官网](https://voyager67.github.io/freefall-windows/) · 个人维护

**Windows 语音+屏幕 AI 桌面代理：说话即可操作电脑**

基于 Rust、Tauri v2 与 Win32 API 的开源 Windows 10/11 桌面代理，是 walidboulanouar/freefall 的非官方 Windows 版。通过免手 VAD 语音循环与屏幕捕获驱动多步任务执行：浏览器与系统操作、38 条零 AI 即时命令、任务队列与步骤追踪。四档执行模式（Dry-run/Guide/Background/Drive）、鼠标键盘即时接管、Esc×2 终止、密钥存于 Windows Credential Manager。采用 BYOK 或本地 Ollama，需 Python 3.11+，源码构建需 Rust 与 MSVC 工具链。当前为 beta 版本。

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

- 免手 VAD 语音循环，支持说话中打断与边说边执行
- 四档执行模式与鼠标/键盘即时物理接管、Esc×2 急停
- 128 条 LIFO ActionJournal 支持零 LLM 撤销
- 支持 Gemini/OpenAI/Anthropic/DeepSeek/OpenRouter/本地 Ollama

## 适用场景

- 语音免手操控 Windows 完成多应用串联任务
- 离线场景下用本地 Ollama 驱动桌面自动化
- 需要随时物理接管与急停的自动化操作

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### **Hands-free open-source alternative to OpenAI Skydive — native on Windows 10 & 11.**
> L8: *Voice + screen AI desktop agent built with Rust, Tauri v2, and native Win32 APIs. Zero Electron bloat. Works with G
> L52: - 🎙️ **Hands-Free Voice Control (`Wake` + Auto-STT)** — Native WebAudio Voice Activity Detection (VAD) mic loop wit

## 星数曲线

```mermaid
xychart-beta
    title "voyager67/freefall-windows 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 34
    line [10, 17, 28, 29, 31, 30, 31, 32, 32]
```

2026-12-24 10 → 2027-01-02 32（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dbd39a97d4fc` · [字段定义](../../DATASET.md)*
