# fredigyn/J.A.R.V.I.S

⭐ 4 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fredigyn/J.A.R.V.I.S) · [官网](https://www.youtube.com/watch?v=sjdz6Nztrhg) · 个人维护

**Windows 免费语音助手：Gemini Live 对话 + OpenCode 执行 PC 任务**

面向 Windows 10/11 的桌面语音助手：透明悬浮头像窗口（PyWebView + WebView2），语音会话基于 Gemini Live 4 的 WebSocket 实时协议（PCM 音频输入/输出、可配置声音、pt-BR 配置、会话恢复）。简单问答由 Gemini 直接语音回答；文件、命令、自动化等 PC 操作通过 `enviar_para_opencode` 工具转交 OpenCode CLI 后台执行并由 Gemini 语音播报结果。面板还可切换 ChatGPT + Claude 大脑。安装需预置 Python 3.11、Node.js 与 OpenCode，经 bat 脚本一键初始化 venv 并创建桌面快捷方式；ChatGPT 大脑需另装 Chrome（可选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live 4 WebSocket 实时语音会话，16kHz 麦克风输入 / 24kHz 音频输出
- 语音指令转交 OpenCode CLI 在 PC 上执行文件/命令/自动化任务
- 面板多大脑：OpenCode (DeepSeek) / ChatGPT + Claude 可切换
- 悬浮透明头像带 6 种可视化状态（listening/thinking/speaking 等）

## 适用场景

- 语音向 PC 下达文件与命令操作指令
- 用 Portuguese (pt-BR) 语音对话提问并获得朗读回答
- 在 Windows 桌面挂一个可拖拽的语音助手头像

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Assistente pessoal por voz para Windows com avatar flutuante transparente (derivado do `Reator jarvis.html`),
> L63:  ("Encaminhando para o sistema, senhor") e chama a tool `enviar_para_opencode(tarefa, detalhes)`.
> L83: |`gemini_live.py`|WebSocket Gemini Live 4, áudio PCM (mic 16 kHz / saída 24 kHz), tool|

## 星数曲线

```mermaid
xychart-beta
    title "fredigyn/J.A.R.V.I.S 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6f874075d954` · [字段定义](../../DATASET.md)*
