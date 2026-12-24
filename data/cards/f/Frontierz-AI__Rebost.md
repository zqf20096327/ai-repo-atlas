# Frontierz-AI/Rebost

⭐ 54 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Frontierz-AI/Rebost) · [官网](https://rebost.ai/) · 组织维护

**本地运行的桌面 AI 文档问答应用：对本地文件提问并给出引用**

面向 Mac、Windows 与 Linux 的桌面应用（MIT 许可、无需账号），在本机运行下载好的 AI 模型，对用户文件夹（Shelf）中的文档进行检索问答，答案附带可溯源的文件引用。核心机制：Shelf 索引文件夹内容（默认上限 1,000 个文件）、Recipe 复用提示词、House rules 全局指令、默认关闭的联网查询开关。语音输入与录音转写由 whisper.cpp 在本地完成。文档不上传，网络仅用于下载模型与检查更新。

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

- 本地模型生成回答，每个答案引用所依据的源文件
- Shelf 机制将文件夹链接为可检索知识库，支持 PDF/Word/Excel/EPUB 等格式
- whisper.cpp 本地语音转写，支持录音时间点引用与会议纪要草稿
- Chat 可生成 Word/Markdown/HTML/CSV 等文件并整理文件夹（操作需确认）

## 适用场景

- 对本地文档库提问并获得带文件出处的回答
- 团队每人独立安装，共享文件夹各自索引，不经中间服务器
- 离线环境（无联网）下处理录音转写与文档检索
- 用 Recipe 与 House rules 固化重复性问答流程

## 场景标签

`文档问答` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: Rebost is a desktop application for Mac, Windows, and Linux. It runs an AI on the machine where it is installed and 
> L9: Documents reach the AI through a Shelf, a folder on the same machine that a conversation can be pointed at. Chat sea
> L11: The first launch offers an AI sized for the machine's memory and downloads it. That file stays on disk, and every l

## 星数曲线

```mermaid
xychart-beta
    title "Frontierz-AI/Rebost 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-14", "2026-12-24"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 54]
```

2026-11-25 51 → 2026-12-24 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `22736a65bcf7` · [字段定义](../../DATASET.md)*
