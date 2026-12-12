# zhouxiaoka/autoclip

⭐ 23,785 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**本地运行的 AI 长视频自动切片工具，附 MCP 服务器**

开源桌面工具（MIT），将链接、本地视频或直播回放中的播客、访谈、课程等长视频自动剪成竖版/横版短视频，烧录字幕、生成封面与发布文案，导出适配 TikTok、Shorts、Reels、抖音、小红书、B 站等平台。切片与渲染在本机执行，可自带 API key，或搭配 Ollama/LM Studio 与 Whisper/SenseVoice 完全离线运行。提供桌面安装包（Python 与 FFmpeg 内置）、CLI/MCP 接入与 Docker Web 版。Windows 安装包目前未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从链接/本地文件/直播回放生成分段短片、字幕、封面与文案
- MCP 服务器（uvx autoclip-mcp）供 Claude Code、Cursor 等 agent 调用
- 本地优先：切片与渲染在本机完成，无上传队列与订阅费
- AI Style Cloner 将参考短片提取为可复用模板包

## 适用场景

- 把播客和访谈批量剪成短视频发布到各平台
- 给直播录像自动切出高光片段
- 让 AI 编码 agent 通过 MCP 直接在终端切片视频

## 场景标签

 · 领域:内容创作/视频工具

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L49: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 9066 --> 25123
    line [10404, 10454, 10509, 10599, 10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686, 21461, 22062, 22331, 22622, 23075, 23621, 23785]
```

2026-11-13 10,404 → 2026-12-12 23,785（+13,381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1bb2bef23eae` · [字段定义](../../DATASET.md)*
