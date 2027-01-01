# Frontierz-AI/Rebost

⭐ 54 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Frontierz-AI/Rebost) · [官网](https://rebost.ai/) · 组织维护

**本地桌面应用：对本地文件问答并生成文档，数据不出机器**

基于 Tauri/Rust/Svelte 的桌面应用，覆盖 Mac、Windows 与 Linux，在安装机器上运行 AI 并对本地文档回答问题。核心机制：通过 Shelf 将文件夹挂入检索，回答附引用并链接到源文件；Recipe 保存可复用提示词，House rules 是全局固定指令；语音转写用 whisper.cpp 本地完成；可生成 Word/Markdown/HTML/CSV 等文件并整理 Shelf 文件夹。MIT 许可、免费、无账号。文档不上传，联网仅用于下载 AI 与检查更新，Online 检索默认关闭。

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

- 本地 RAG：Shelf 挂接文件夹，回答附可点击的文件引用
- whisper.cpp 本地语音转写，支持 MP3/M4A/WAV/FLAC/OGG 及时间戳引用
- Recipes 保存提示词，House rules 全局生效；可读取 PDF/Office/EPUB/邮件等格式
- 支持本地图像问答、文件生成与受审批的文件夹整理

## 适用场景

- 在本地向 AI 提问并引用自己的文档
- 团队各装一份，指向共享文件夹协作，无需服务器
- 转写会议录音并起草会议纪要
- 按行业模板（律所、税务、物业等）一键启用预设 Recipes

## 场景标签

`RAG` `文档问答` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: Rebost is a desktop application for Mac, Windows, and Linux. It runs an AI on the machine where it is installed and 
> L9: Documents reach the AI through a Shelf, a folder on the same machine that a conversation can be pointed at. Chat sea
> L73: With voice on, the microphone button in the composer (⌘⇧D on a Mac, Ctrl+Shift+D on Windows and Linux) writes what 

## 星数曲线

```mermaid
xychart-beta
    title "Frontierz-AI/Rebost 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-14", "2027-01-01"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-12-03 52 → 2027-01-01 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c98a62bf934d` · [字段定义](../../DATASET.md)*
