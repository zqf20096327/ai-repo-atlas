# Frontierz-AI/Rebost

⭐ 54 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Frontierz-AI/Rebost) · [官网](https://rebost.ai/) · 组织维护

**本地桌面应用：在个人电脑上离线问答自己的文档**

基于 Tauri/Rust/Svelte 的跨平台桌面应用（Mac/Windows/Linux），在本机运行 AI 对本地文档做问答。核心机制：把文件夹链接为 Shelf，由 Chat 检索并回答，每条答案带指向源文件片段的引用；首次启动按机器内存推荐并下载 AI 模型，之后离线生成。附加功能：可复用提示（Recipes）、全局指令（House rules）、语音转录（whisper.cpp，465MB 模型）、文件生成（Word/Markdown/HTML/CSV 等）与 Shelf 文件整理。MIT 许可、免账号。联网仅用于下载模型与检查更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地检索问答，答案逐条引用来源文件与片段
- 首次启动按机器内存推荐可运行的 AI 模型
- whisper.cpp 本地语音转录（录音与麦克风输入，465MB 模型）
- 支持 PDF/Office/EPUB/邮件/网页等文档格式及音频转录

## 适用场景

- 在不上传文件的前提下向自己的文档提问
- 团队每人本地安装，指向共享文件夹问答
- 会议录音转录并生成纪要
- 把每周重复的请求存为 Recipe 一键复用

## 场景标签

`文档问答` `语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Rebost is a desktop application for Mac, Windows, and Linux. It runs an AI on the machine where it is installed and 
> L9: Documents reach the AI through a Shelf, a folder on the same machine that a conversation can be pointed at. Chat sea
> L73: With voice on, the microphone button in the composer (⌘⇧D on a Mac, Ctrl+Shift+D on Windows and Linux) writes what 

## 星数曲线

```mermaid
xychart-beta
    title "Frontierz-AI/Rebost 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-14", "2026-12-21"]
    y-axis "stars" 49 --> 55
    line [50, 51, 52, 53, 54, 54]
```

2026-11-22 50 → 2026-12-21 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `097487b8206a` · [字段定义](../../DATASET.md)*
