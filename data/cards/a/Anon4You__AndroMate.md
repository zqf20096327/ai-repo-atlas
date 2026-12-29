# Anon4You/AndroMate

⭐ 37 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Anon4You/AndroMate) · 个人维护

**Android/Termux 语音控制 AI 助手，可对话并操控手机**

运行于 Termux 的 AI 助手，通过 CLI、语音、Telegram Bot 与 Web Dashboard 四种交互方式，将 LLM 对话与设备控制结合：发送短信、拨打电话、查看通话记录、管理联系人、执行 shell 命令、调节亮度音量、拍照、开关 WiFi 与手电筒。语音输入用 termux-speech-to-text，语音反馈用 termux-tts-speak。任何 OpenAI 兼容 API 均可作为后端，通过 /provider 命令的菜单界面添加、切换、测试，无预配置模型。Web 面板默认仅监听 localhost，外网暴露需设置 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/语音/Telegram/Web 四种交互入口控制同一设备
- 任意 OpenAI 兼容 API 可接入，含 OpenRouter/Ollama/LM Studio/vLLM/Groq/Together 预设
- 设备控制：短信、通话、联系人模糊搜索、shell、拍照、网络开关
- termux-speech-to-text 语音识别与 termux-tts-speak 语音反馈

## 适用场景

- 在 Android 手机上免手操作，用语音发短信、打电话、查联系人
- 通过 Telegram 在远程用自然语言控制家里/口袋里的设备
- 接入本地 Ollama 端点在手机端离线使用 LLM 对话
- 用浏览器面板管理多个 AI provider 并对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  Your AI-powered Android assistant — chat, call, text, control.
> L33: - **Multi-Provider AI** — Use any OpenAI-compatible API: OpenAI, OpenRouter, Ollama, LM Studio, vLLM, Groq, Togethe
> L43: - **SMS & Calls** — Send SMS, view call logs with contact names, make calls

## 星数曲线

```mermaid
xychart-beta
    title "Anon4You/AndroMate 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-06", "2026-12-28", "2026-12-29"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-30 34 → 2026-12-29 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f982772b90d1` · [字段定义](../../DATASET.md)*
