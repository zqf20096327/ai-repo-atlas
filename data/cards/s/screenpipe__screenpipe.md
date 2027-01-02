# screenpipe/screenpipe

⭐ 22,935 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/screenpipe/screenpipe) · [官网](https://screenpipe.com) · 组织维护

**本地持续录屏工具，把屏幕/音频历史交给 AI agent 使用**

源代码可见的桌面应用与 CLI：以事件驱动方式捕获屏幕截图与无障碍树（OCR 兜底）、系统音频与麦克风输入（本地 Whisper Large-V3-Turbo 或云端 Deepgram 转写），支持说话人识别。历史数据默认存于本机，可通过自然语言搜索（SQLite FTS5）、时间线回放、REST API（默认端口 3030）与 JS/TS SDK 访问。通过 MCP server 接入 Claude Desktop、Cursor 等客户端；Pipes 插件以 markdown 定义定时 AI agent，并带 YAML 权限控制。商业使用需购买许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.3 天,年发版 100,159 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)
- 安装:npm 包 `screenpipe` 月下载 26,560
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 事件驱动捕获：截图+无障碍树，OCR 兜底，本地 Whisper 转写
- MCP server 接入 Claude Desktop、Cursor、Cline、Continue 等客户端
- Pipes 插件：markdown 定义的定时 AI agent，含确定性三层权限控制
- 本地 REST API + JS/TS SDK + 原始 SQL 访问

## 适用场景

- 记录并检索曾看过的屏幕内容与会议对话
- 发现重复工作流并交给现有 AI agent 自动化
- 为 AI 编程助手提供工作上下文
- 开发者用 REST API/SDK 构建基于屏幕历史的应用

## 场景标签

`工作流自动化` `语音识别` `OCR` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L9:  24/7 screen recording for AI
> L62: - captures full accessibility tree, OCR as fallback, transcription, speakers, keyboard inputs, app switches
> L149: Pipes are scheduled AI agents defined as markdown files. Each pipe is a `pipe.md` with a prompt and schedule — scr

## 星数曲线

```mermaid
xychart-beta
    title "screenpipe/screenpipe 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22619 --> 22955
    line [22647, 22658, 22664, 22682, 22701, 22722, 22730, 22743, 22759, 22771, 22780, 22784, 22799, 22803, 22813, 22820, 22830, 22839, 22842, 22850, 22860, 22866, 22874, 22900, 22913, 22927, 22927]
```

2026-12-04 22,647 → 2027-01-02 22,927（+280）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8341b64c3f72` · [字段定义](../../DATASET.md)*
