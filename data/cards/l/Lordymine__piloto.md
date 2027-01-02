# Lordymine/piloto

⭐ 8 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Lordymine/piloto) · 个人维护 · 中文 README

**语音/文本操控 Windows 电脑的开源 AI 代理**

面向 Windows 10/11 x64 用户的桌面代理应用：通过 Ctrl+Space 呼出悬浮条，用语音或文本下达目标，模型读取屏幕与控件名后生成步骤并执行点击、输入、开窗、调音量等操作；简单短语本地直接执行，复杂任务进入 agent 模式分步推进，变更性动作逐项请求确认，用户触碰鼠标立即中断。支持 Gemini Live 实时语音、Groq/Google 云端或本地 Whisper 转录，连接 ChatGPT(Codex)、OpenAI Realtime、OpenRouter、任意 OpenAI 兼容 API 及 Ollama 等本地模型。当前为 0.0.1-alpha，仅支持 Windows，安装器未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- agent 模式分步规划执行，点击/输入/开窗/标记/录屏均可操作
- 行动防护：目标校验、变更动作逐项确认、触碰鼠标即交还控制
- Gemini Live 实时语音对话，复杂任务委派给 GPT 代理
- 本地 Whisper 与 Ollama/MonstarX Studio/MiniCPM 可全离线运行

## 适用场景

- 仅凭语音操作电脑，包括未做无障碍设计的应用
- 口述批量完成重复性小任务（开程序、排窗口、调音量）
- 在不便用手的场景下通过唤醒词下达指令
- 用本地模型让音频与画面不出本机

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: A Windows agent that sees your screen, understands your request, by voice or text, and gets it done: clicks, keyboar
> L71: |🧭|**An agent that operates your PC**|Click, drag, type, use shortcuts, open any installed app by name, scroll, foc

## 星数曲线

```mermaid
xychart-beta
    title "Lordymine/piloto 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 9
    line [4, 7, 8, 8]
```

2026-12-19 4 → 2027-01-02 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d909ae91c264` · [字段定义](../../DATASET.md)*
