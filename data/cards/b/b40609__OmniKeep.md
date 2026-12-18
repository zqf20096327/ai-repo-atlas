# b40609/OmniKeep

⭐ 6 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/b40609/OmniKeep) · 个人维护 · 中文 README

**自托管链接收藏库：发链接自动读内容并生成摘要，之后可搜索提问**

面向个人的自托管多模态收藏工具：通过 Telegram/LINE 机器人、网页、iOS 捷径或 MCP 把链接交给它，抓取网页、YouTube/Bilibili 影片与社群贴文内容后由接入的 AI 生成摘要与标签，数据存本机 SQLite（FTS5 全文检索 + sqlite-vec 语义检索，RRF 合并），支持对收藏内容提问并附引用来源。未接 AI 时仍可收藏并标示「尚未分析」。支持 Docker 部署、每日自动备份与 REST API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram 机器人为主要收录入口，收录后回覆摘要卡
- 支持 OpenAI 兼容 /v1、Google Gemini、本机 Ollama 三种 AI 协议，可配置备援顺序
- 全文检索（SQLite FTS5 trigram）与语义搜索（sqlite-vec）用 RRF 合并
- 本地语音转录（faster-whisper，GPU CUDA/CPU 自动切换）与关键帧 OCR 为选装

## 适用场景

- 在 Telegram 看到值得留的链接随手转发，之后用语义搜索找回
- 把 YouTube/Bilibili 影片自动整理成带时间戳的逐字稿与重点
- 自托管保存网页快照，原网页失效后仍可阅读
- 通过 MCP 让本机 agent 检索收藏并把结论写回

## 场景标签

`知识库管理` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **Self-hosted link keeper: send a link, it reads it for you, find it or ask about it later.**
> L26: 2. **幫你讀完**：網頁、影片（YouTube、Bilibili、短影音）、社群貼文（Threads、X）都會抓下內容，交給你接上的 AI 寫出摘要與重點。
> L27: 3. **找得到**：之後用關鍵字或語意搜尋，或直接在搜尋框提問，回答會附上引用的收藏。
> L161: 支援三種協定：OpenAI 相容（`/v1`）、Google Gemini、本機 Ollama。儲存後立即生效，不必重啟。

## 星数曲线

```mermaid
xychart-beta
    title "b40609/OmniKeep 星数(近 3 点)"
    x-axis ["2026-10-28", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-10-28 3 → 2026-12-18 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `86af68a3d706` · [字段定义](../../DATASET.md)*
