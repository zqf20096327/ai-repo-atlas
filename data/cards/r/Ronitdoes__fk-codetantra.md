# Ronitdoes/fk-codetantra

⭐ 42 · PowerShell · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Ronitdoes/fk-codetantra) · 个人维护

**Windows 屏幕捕获排除的 AI 桌面悬浮窗，支持 Groq/Gemini**

面向 Windows 10/11 x64 的桌面悬浮窗应用，将自身从屏幕捕获中排除，提供 Normal Mode 与低视觉占用的 Exam Mode 两种界面。通过浏览器 DOM、Accessibility Tree 或屏幕 OCR 三级优先级提取当前页面文本并发送给 Groq 或 Gemini 模型，答案流式返回。API 密钥经 DPAPI 按用户加密存储，提供 PowerShell 安装脚本（校验 SHA-256）、计算器伪装、三击 Esc 紧急清除等机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕文本提取链：Browser DOM → Accessibility Tree → Screen OCR
- 支持 Groq 与 Gemini (Google AI Studio) 两种 Provider 及自定义模型 ID
- Exam Mode 低透明度圆点界面与捕获后自动提交
- API 密钥 DPAPI 加密存储，提供 --ephemeral 仅内存模式

## 适用场景

- 在屏幕上以低占用悬浮窗向 LLM 提问并流式获取回答
- 一键截取当前屏幕/页面文本并自动发送给模型求解
- 需要悬浮窗不被录屏或共享捕获到的场景

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A lightweight, screen-capture-excluded AI desktop overlay for **Windows 10/11 (x64)** supporting **Groq** and **Gemi
> L56:  - Extracts text automatically in priority order: **Browser DOM** (when debugging port is available) → **Accessibil

## 星数曲线

```mermaid
xychart-beta
    title "Ronitdoes/fk-codetantra 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 41 --> 44
    line [42, 43, 42, 42]
```

2026-12-18 42 → 2027-01-02 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `650d3c393575` · [字段定义](../../DATASET.md)*
