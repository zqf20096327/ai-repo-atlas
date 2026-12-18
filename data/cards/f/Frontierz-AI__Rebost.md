# Frontierz-AI/Rebost

⭐ 54 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Frontierz-AI/Rebost) · [官网](https://rebost.ai/) · 组织维护

**本地离线桌面应用：对个人文件提问并给出带引用的回答**

Rebost 是一款 Mac/Windows/Linux 桌面应用，在本机运行 AI 模型，对本地文档回答问题并附文件级引用。核心机制：通过 Shelf 将文件夹链接为可检索语料（支持 PDF/Office/OpenDocument/邮件/EPUB/Markdown/网页等格式），Chat 检索后生成带引用的回答；首启按内存推荐并下载模型，无账户、MIT 许可。附带 Recipe 复用提示词、House rules 全局指令、whisper.cpp 本地语音转录与语音输入。文档不上传，联网查询默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地生成回答并为每条回答附文件引用与原文片段
- Shelf 文件夹检索（默认上限 1,000 文件，可调整）与离线全文搜索
- whisper.cpp 本地转录录音（MP3/M4A/WAV/FLAC/OGG）与语音输入
- Recipe 复用提示词、House rules 常设指令、文件整理操作先批准后执行

## 适用场景

- 在本地向 PDF、Word、邮件等文档提问并获得带出处的回答
- 不联网环境下整理会议录音并起草会议纪要
- 让 AI 在指定文件夹内排序或重命名文件并逐一审批
- 团队每人本地安装并指向共享文件夹，无需中间服务器

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Rebost is a desktop application for Mac, Windows, and Linux. It runs an AI on the machine where it is installed and 
> L9: Documents reach the AI through a Shelf, a folder on the same machine that a conversation can be pointed at. Chat sea
> L11: The first launch offers an AI sized for the machine's memory and downloads it. That file stays on disk, and every l

## 星数曲线

```mermaid
xychart-beta
    title "Frontierz-AI/Rebost 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-14", "2026-12-18"]
    y-axis "stars" 48 --> 55
    line [49, 50, 51, 52, 53, 54, 54]
```

2026-11-19 49 → 2026-12-18 54（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ea10f06a6ab9` · [字段定义](../../DATASET.md)*
