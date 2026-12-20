# Frontierz-AI/Rebost

⭐ 54 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Frontierz-AI/Rebost) · [官网](https://rebost.ai/) · 组织维护

**本地运行的桌面 AI：对电脑内文档提问并给出带引用的回答**

面向 Mac/Windows/Linux 的桌面应用，在用户本机运行 AI 模型，通过 Shelf（本地文件夹链接）读取 PDF、Office、EPUB、邮件、音频等文件，回答基于检索结果生成并附引用链接。核心机制：Chat 对话、可复用提示 Recipe、全局指令 House rules、默认关闭的联网查询开关；语音转写由 whisper.cpp 本地完成。安装器形式分发，无需账号，MIT 许可，无付费层级。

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

- 本地 RAG：文档不上传，答案附引用并可回溯到源文件段落
- Shelf 文件夹索引（默认扫描 1,000 个文件），支持离线文件搜索
- 音频文件转写与会议纪要草稿，转写由 whisper.cpp 在本机完成
- 支持生成 Word/Markdown/HTML/CSV/TSV 文件及图片问答

## 适用场景

- 在本地对个人文档、邮件、会议录音提问并获取带出处的回答
- 团队各成员在自己电脑上索引共享文件夹，不经过服务器
- 录制会议后生成纪要草稿并按时点核对录音
- 把每周重复的提问保存为 Recipe 一键复用

## 场景标签

`RAG` `文档问答` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: Rebost is a desktop application for Mac, Windows, and Linux. It runs an AI on the machine where it is installed and 
> L9: Documents reach the AI through a Shelf, a folder on the same machine that a conversation can be pointed at. Chat sea
> L73: With voice on, the microphone button in the composer (⌘⇧D on a Mac, Ctrl+Shift+D on Windows and Linux) writes what 

## 星数曲线

```mermaid
xychart-beta
    title "Frontierz-AI/Rebost 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-14", "2026-12-20"]
    y-axis "stars" 48 --> 55
    line [49, 50, 51, 52, 53, 54, 54]
```

2026-11-21 49 → 2026-12-20 54（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `746ffd09a52b` · [字段定义](../../DATASET.md)*
