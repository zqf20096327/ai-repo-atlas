# cesarkali/Flow-Voice

⭐ 11 · HTML · GPL-3.0 · 推送 2026-11-18 · [GitHub](https://github.com/cesarkali/Flow-Voice) · [官网](https://flowvoice.caliberda.com.br) · 个人维护

**Windows 全局语音听写工具：按快捷键说话，文本落到光标处**

基于 Tauri 2（Rust）+ Svelte 5 的 Windows 10/11 桌面应用，常驻系统托盘，在任何应用中通过全局快捷键将语音转为带标点的文本并粘贴到光标处。提供 5 种 AI 文本风格、34 种语言翻译、对选中文本下达指令的命令模式、拼写校对、语音助手（可配 Tavily 联网搜索）。云端模式使用用户自配的免费 API key（支持多 key 自动轮换），本地模式经 whisper.cpp 完全离线运行，密钥存于 Windows 凭据管理器。GPL-3.0，不接受 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- whisper.cpp 本地离线转录，模型 31 MB–547 MB 按需下载，含巴西葡萄牙语微调的 Distil Large v3
- 多提供商免费 API key 自动轮换，模型被下线时自动查找并测试替代模型
- 按应用切换听写风格，通过浏览器标签识别 Gmail、WhatsApp Web 等网页应用
- 34 种语言翻译、命令模式、拼写校对与语音助手

## 适用场景

- 在邮件、聊天、编辑器中用语音代替打字输入
- 对选中的文本口述"总结"或"更正式"等指令
- 无网络环境下在本机完成语音转文字

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: Aperte um atalho, fale, e o texto aparece onde está o cursor: limpo, pontuado e no estilo que você escolher. O Flow
> L25: - **100% offline** com whisper.cpp: modelos de 31 MB a 547 MB baixados sob demanda, incluindo um *Distil Large v3* 
> L64: Stack: **Tauri 2** (Rust) + **Svelte 5** + Vite. Transcrição local com whisper.cpp via `whisper-rs`.

## 星数曲线

```mermaid
xychart-beta
    title "cesarkali/Flow-Voice 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-26", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-19 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `54bba46601e5` · [字段定义](../../DATASET.md)*
