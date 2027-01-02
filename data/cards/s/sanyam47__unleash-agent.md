# sanyam47/unleash-agent

⭐ 35 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/sanyam47/unleash-agent) · 个人维护

**本地运行的 Windows AI 助手：语音对话、控制电脑并手机远程访问**

面向 Windows PC 的离线优先 AI 助手（v3.0.0），本地 Ollama 模型（1.5B–14B+）驱动语音交互（Silero VAD + faster-whisper + Piper TTS）、桌面悬浮 3D HUD、手势光标与文件/照片记忆（Vector-KV + WinOCR）。通过 Tailscale 配对 Android 手机实现全双工通话、远程摄像头/麦克风与对讲。包含 Agent Studio（工具执行、仓库索引）、Model Forge（Kaggle QLoRA 微调、GGUF 导出）及 6 层 DoD 质量门与零出网 Docker 沙箱测试。限制：完整体验依赖 Windows 10/11 与 Tailscale，移动端需 Android APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Silero VAD + faster-whisper 本地语音输入与 Piper TTS 全双工通话
- Vector-KV 记忆 + WinOCR 支持 PDF/照片离线知识提取
- See→Act→Verify 闭环控制 Windows UI（UIA/CDP）
- 5 档硬件自适应 harness，6 GB 笔记本 GPU 可运行

## 适用场景

- 离线环境用语音操控 Windows 电脑执行任务
- 手机远程与家中笔记本通话或查看摄像头
- 在本地对开源模型做 QLoRA 微调并部署到 Ollama

## 场景标签

`AI 助手` `微调` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **An offline-first AI OS pilot & Android companion (`v3.0.0`) with full-duplex voice calling, remote webcam/mic, Vec
> L42: * **Pick Your Own Model** — switch between any installed Ollama model (`1.5B`, `8B`, `14B+`) from either your desk 
> L52: * **Agent Studio:** Run local Ollama models with **Vector-KV: ON/OFF** neural PDF/photo memory, **Agentic: ON** too

## 星数曲线

```mermaid
xychart-beta
    title "sanyam47/unleash-agent 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2026-12-31", "2027-01-02"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-12-03 32 → 2027-01-02 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `123ff1dc6a44` · [字段定义](../../DATASET.md)*
