# Kaspler/wavescribe

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Kaspler/wavescribe) · [官网](https://wavescribe.org) · 个人维护

**在本地转录并翻译广播电台内容，供听障、跨语言与 OSINT 用户使用**

一款 macOS（Apple Silicon）应用，通过 SDR 接收器或互联网电台接收 FM/网络广播，用本地模型做语音识别与翻译，可同时处理多个电台并按关键词或自然语言规则触发警报；文本与音频存于本地 SQLite，支持搜索、Ask 问答与摘要。通过 MCP 服务器、CLI（JSON 输出）和 HTTP API 供 AI agent 与其他程序读取。处于早期 alpha，未签名需绕过 macOS 首次打开提示，明确声明不可作为安全系统使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行语音识别与翻译，25 种欧洲语言（Whisper 约 100 种），配 SDR 接收器可完全离线
- MCP 服务器、CLI 与 HTTP API 让 AI agent 搜索、提问、摘要并接收警报
- 多电台同时转录，关键词规则与自然语言规则警报（ntfy、webhook、Meshtastic）
- 本地 SQLite 全文搜索，原文与译文均可检索、回放

## 适用场景

- 不懂当地语言时阅读本地电台的新闻与公告
- 听障人士逐句阅读电台广播内容
- 记者与 OSINT 分析员多语言跟踪并检索大量电台
- 断网或灾害场景下用接收器离线获取广播信息

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Wavescribe transcribes and translates FM and internet radio locally, on your own computer.** For
> L5: (SDR), and runs speech-to-text and translation with local models, for several stations at once. When
> L57: - **An MCP server**, `wavescribe mcp`, offers the API's operations as tools. With a `read` token

## 星数曲线

```mermaid
xychart-beta
    title "Kaspler/wavescribe 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-30"]
    y-axis "stars" 5 --> 15
    line [6, 7, 10, 11, 12, 13, 14, 14]
```

2026-12-01 6 → 2026-12-30 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5bb9e5191880` · [字段定义](../../DATASET.md)*
