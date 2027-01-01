# GooDAnDReaDY/VoiceDeck

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/GooDAnDReaDY/VoiceDeck) · [官网](https://voicedeck.dev) · 个人维护

**Windows/Linux 离线语音输入工具：本地识别+翻译+润色，数据不出机**

基于 Rust 与 Tauri 2 的开源离线语音打字应用：按住全局快捷键说话，文字直接落到任意应用的光标处，另支持系统音频转录、本地翻译（OPUS-MT/M2M100/NLLB）与 llama.cpp 助手文本编辑。内置 90 个 ASR 模型目录（transcribe.cpp/ggml），可按 URL 引入自定义 GGUF。音频与转录默认留在本机，无遥测；远程后处理需显式配置后才启用。Windows x64 为主要平台，Linux 支持 X11 与 Wayland，macOS 为实验性构建。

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

- 90 个 ASR 模型目录 + 自定义 GGUF（SHA-256 校验）引入
- 全局快捷键听写，光标处直接输出；系统音频捕获与转录
- 本地翻译与 llama.cpp 文本润色，回环服务器 bearer token 保护
- 历史记录 2000 条与 MD/JSON/TXT 导出，AES-256-GCM LAN 同步

## 适用场景

- 在 Telegram、编辑器或 IDE 中用语音替代打字
- 不想让语音数据上云的隐私敏感用户
- 转录窗口内播放的音频内容
- 对听写文本做本地翻译或二次润色

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L28: **VoiceDeck — open-source offline voice typing for Windows and Linux.** Dictate into any app, transcribe system aud
> L40: |Local recognition on transcribe.cpp (ggml)|Speech and text stay on your computer by default, no mandatory cloud ac
> L46: |Local OPUS-MT / M2M100 / NLLB and llama.cpp assistant|Local translation and editing run on a loopback server with 

## 星数曲线

```mermaid
xychart-beta
    title "GooDAnDReaDY/VoiceDeck 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2027-01-01"]
    y-axis "stars" 2 --> 14
    line [3, 13, 13]
```

2026-12-14 3 → 2027-01-01 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e08383cb638c` · [字段定义](../../DATASET.md)*
