# pantafive/stenografista

⭐ 15 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pantafive/stenografista) · [官网](https://stenografista.com) · 个人维护

**macOS 通话录制应用：本地转录、说话人分离与摘要**

一款 macOS 应用，检测到任意应用中的通话（Zoom、Telegram、Discord、FaceTime、浏览器中的 Google Meet 等）后经确认开始录音，将本方麦克风与对方声音分轨保存；随后用本地模型完成转录（Whisper、Parakeet、GigaAM 多引擎）、说话人分离与命名、按主题生成摘要。全部记录以普通文件（M4A/SRT/Markdown/YAML）存放在用户选定文件夹，支持全文检索与逐行回放。内置本地 MCP 服务器，默认关闭，供 Claude Code、Codex、Cursor 等 agent 读取和回写记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测任意应用的通话并经确认录音，本方与对方声音分轨保存
- 多种本地语音引擎：Whisper、Parakeet（25 种欧洲语言）、GigaAM（俄语）
- 说话人分离与命名，已命名声音在后续录音中被识别并带置信标记
- 本地 MCP 服务器供 Claude Code/Codex/Cursor 等 agent 列表、搜索、回写记录

## 适用场景

- 录制并归档网络通话，事后按全文检索回放
- 为会议通话生成分说话人转录与主题摘要
- 让本地 agent 通过 MCP 检索和整理历史通话记录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: A macOS app that records your calls and turns them into searchable transcripts and summaries on your Mac. It notices
> L27: - Several local speech engines: Whisper (small, large-v3-turbo, large-v3), Parakeet for 25 European languages and G
> L66: - A local MCP server lets Claude Code, Codex, Cursor and other agents list, search and read recordings, re-transcri

## 星数曲线

```mermaid
xychart-beta
    title "pantafive/stenografista 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-24"]
    y-axis "stars" 9 --> 16
    line [10, 12, 13, 14, 15, 15]
```

2026-12-05 10 → 2026-12-24 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d85beb2b4351` · [字段定义](../../DATASET.md)*
