# chongyangzhang92-hub/codex-go

⭐ 157 · Kotlin · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/chongyangzhang92-hub/codex-go) · [官网](https://solnext.app/) · 个人维护 · 中文 README

**在 Android 手机上运行 Codex CLI 与虚拟屏自动化的 AI 客户端**

codex go 是一个开源（Apache-2.0）移动端应用，在 Android 10–17 上提供语音对话、Codex CLI 终端（支持多轮对话、内联 shell、Bash PTY 模式）以及 1–4 个虚拟屏的手机自动化。内置 Dot 云端伴侣工作流、BYOK 多供应商配置（一个配置档案共享聊天/agent/视觉/语音等六类任务）、APK 内自编译源码循环（诊断、修补 Kotlin 源码并在设备上重建预览 APK）。iOS 与鸿蒙版本不支持虚拟屏任务，仅提供多协议编码与推理。安装方式包括 Android APK、iOS ipa sideload 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android 端 Codex CLI 终端，支持多轮对话、内联 !shell 与 /sh Bash PTY 模式
- Skydive 引擎支持 1–4 个虚拟屏的实时语音手机自动化（Android 10–17，免 Root）
- BYOK 配置：DeepSeek、OpenAI、Claude、Gemini、OpenRouter 或自定义端点
- APK 内置完整可编译源码与设备上自构建脚本，可在手机上自我修补并重建预览 APK

## 适用场景

- 在手机上用语音与 Codex 对话并执行任务
- 通过虚拟屏自动化操作抖音、淘宝等本地应用
- 让 agent 在设备上修补自身 Kotlin 源码并重编译 APK
- 在 iOS 或鸿蒙设备上进行多协议编码与推理对话

## 场景标签

`语音 Agent` `编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L40: - **Command panel** opens directly into an interactive **Codex CLI Terminal** supporting multi-turn Codex CLI chat,
> L66:  • Bring Your Own Model (BYOK) : shown running on <code>deepseek-flash</code>, or switch in one tap to OpenAI, Clau
> L95: > **Important Platform Scope**: **iOS and HarmonyOS versions do not support virtual-screen tasks yet (`iOS 和鸿蒙版本暂不支

## 星数曲线

```mermaid
xychart-beta
    title "chongyangzhang92-hub/codex-go 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 134 --> 159
    line [136, 137, 141, 150, 151, 152, 157]
```

2026-12-18 136 → 2026-12-26 157（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d4452ee54c60` · [字段定义](../../DATASET.md)*
