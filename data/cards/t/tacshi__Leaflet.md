# tacshi/Leaflet

⭐ 13 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/tacshi/Leaflet) · [官网](https://leaflet.capyvibe.app) · 个人维护 · 中文 README

**人与 AI agent 共写文档的原生跨平台笔记应用**

以块为单位组织笔记、规格与会议记录的本地优先应用，覆盖 Mac、Windows、iPhone 与 iPad，数据先存本地 SQLite，经 iCloud Drive 或 Supabase 服务器同步。AI 部分：可在行内、选中、侧栏或评论中唤起 agent，编辑以经验证的 `read_page`/`insert_blocks` 等工具调用形式流式写入并合并为一步撤销；支持工作区级 agent、视频字幕读取、网页搜索，并可经 `leaflet mcp` 让 Claude Code、Codex 等外部 agent 操作页面。离线可用本地模型服务器运行 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 编辑以验证工具调用流式写入，合并为单步可撤销操作
- OpenAI 兼容提供商预设与本地服务器（Ollama/LM Studio/llama.cpp/vLLM）
- 经 MCP 向 Claude Code、Codex、Cursor 等外部 agent 开放页面
- 离线优先：本地 SQLite 存储，iCloud Drive 或 Supabase 同步

## 适用场景

- 与 AI 协作撰写规格文档与会议记录
- 让外部 agent 通过 MCP 读写我的笔记页面
- 无网络时用本地模型继续编辑与运行 agent
- 录音转写并逐行命名说话人

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L23: Leaflet keeps your notes, specs and meeting records as pages of blocks, and
> L84: - Ask an agent inline with `@agent`, from a selection, in the side chat or
> L126: - Agents outside the app, such as Claude Code, Codex and Cursor, work on

## 星数曲线

```mermaid
xychart-beta
    title "tacshi/Leaflet 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-21", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-03 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cae8e7f8957e` · [字段定义](../../DATASET.md)*
