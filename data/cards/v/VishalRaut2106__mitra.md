# VishalRaut2106/mitra

⭐ 15 · JavaScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/VishalRaut2106/mitra) · [官网](https://bolomitra.vercel.app/) · 个人维护

**语音控制 Windows/macOS/Linux 桌面的开源助手，支持印地语/英语**

基于 Electron 的桌面语音控制应用：通过唤醒词、本地命令或连接 AI 提供商，执行打开应用、搜索、输入、按编号点击、多步骤屏幕任务等操作。支持 Hindi/English/Hinglish（及 100+ 语言），AI 连接为可选（本地命令无需 API key），可选 Gemini Live、OpenAI Realtime、Ollama 或本地端侧模型（Qwen3-VL 2B + Whisper）。提供 Windows 安装包/便携版、macOS dmg、Linux AppImage，另含无头 CLI，API key 经 OS 凭证库加密，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hey Mitra 唤醒词与本地离线命令（Windows 本地语音识别）
- 本地 Show numbers 模式：编号标签覆盖可点击控件，无需视觉模型
- 可选接入 Gemini Live / OpenAI Realtime / Ollama / 端侧 Qwen3-VL 2B
- API key 经 OS 凭证库加密，无遥测，移动鼠标自动暂停

## 适用场景

- 双手忙时用语音打开应用、搜索 YouTube/Google、输入文字
- 印地语/Hinglish 用户以母语控制桌面
- 通过 Ollama 或端侧模型在本地/私有环境运行屏幕控制
- 终端自动化中用无头 CLI 执行单条指令

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control your desktop in **Hindi, English, or Hinglish** (plus 100+ languages). Ask Mitra to open apps, search YouTub
> L58: 3. **Connect an AI (optional, for full screen vision & voice):**
> L76: |**Built-in Local Commands**|No AI provider required|Offline app launching, browser searches, scrolling, tab switch

## 星数曲线

```mermaid
xychart-beta
    title "VishalRaut2106/mitra 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 8 --> 16
    line [9, 11, 13, 14, 15, 15]
```

2026-12-19 9 → 2026-12-27 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fa8fe5d924d3` · [字段定义](../../DATASET.md)*
