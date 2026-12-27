# fursonek/wingmode

⭐ 51 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/fursonek/wingmode) · [官网](https://fursonek.github.io/wingmode/) · 个人维护

**Windows 桌面语音/视觉 computer-use agent，本地优先**

用 Rust 编写的 Windows 桌面 agent：读取屏幕、控制鼠标键盘，执行用户语音或文字指令（如发邮件、重命名文件、开深色模式），永久性操作前必须经用户真实按键确认。模型可自选（Claude/OpenAI/Gemini/OpenRouter 或本地 Ollama/LM Studio），密钥存于 Windows Credential Manager；语音识别在本地运行（Parakeet TDT 0.6B v3，466 MB 可选下载），无账号、无遥测。提供安装包、zip 版、CLI（wingmode fly/doctor/log）与 MCP 双向集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音与视觉驱动的桌面操作，永久操作前强制本地确认
- 支持云端与本地模型（Ollama/LM Studio），可设花费上限
- MCP server+client，可被 Claude Code/Cursor 等调用
- 本地语音识别与语音合成，无遥测无账号

## 适用场景

- 用语音指挥电脑完成文件整理、邮件撰写等日常操作
- 在本地模型下让 agent 离线操作桌面
- 把屏幕与鼠标能力通过 MCP 提供给已有 agent 使用

## 场景标签

`GUI 自动化` `语音 Agent` `语音识别` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Say what to do, and Wingmode does it on your PC.
> L14: Wingmode is a free, open-source agent for the Windows desktop, and an open alternative to OpenAI
> L144: Wingmode can lend its eyes and hands to an agent you already use, behind the same rules. You let

## 星数曲线

```mermaid
xychart-beta
    title "fursonek/wingmode 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7 --> 55
    line [11, 33, 51]
```

2026-12-25 11 → 2026-12-27 51（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `04d728b665a1` · [字段定义](../../DATASET.md)*
