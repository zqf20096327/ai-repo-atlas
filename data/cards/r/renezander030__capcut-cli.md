# renezander030/capcut-cli

⭐ 1,272 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/renezander030/capcut-cli) · [官网](https://renezander.com/projects/capcut-cli) · 个人维护 · 中文 README

**命令行编辑剪映/CapCut 草稿的 CLI，可供 LLM agent 调用**

以 npm 包与便携二进制发布的 CLI/Node 库，直接读写本地 CapCut/剪映草稿（draft_content.json），无需 API、MCP 服务器或上传，覆盖字幕、SRT/VTT 导入导出、变速、音量、转场、蒙版、模板、TTS 配音、翻译与长视频切短视频等命令。支持四种用法：CLI、typed 库、stdin JSONL 队列（n8n/Make/Coze）、实验性 Wasm 只读 MCP 工具；可将 capcut-edit 技能装进 Claude Code/Codex/Cursor 等 agent。可选依赖 Whisper 与 FFmpeg；未与 ByteDance 关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 CLI 直接读写本地草稿 JSON，输出仍可在 CapCut/剪映中继续编辑
- 一条命令把 capcut-edit 技能安装到 Claude Code、Codex、Cursor 等 agent
- 实验性 Wasm 组件提供三个无文件系统/网络权限的只读检视 MCP 工具
- serve 命令以 JSONL 队列方式供 n8n/Make/Coze 调用

## 适用场景

- 用脚本或 agent 批量给长视频加字幕并剪成短视频
- 在 CapCut/剪映外程序化修改草稿的时间轴与文本
- 让 AI 助手在受限（只读 Wasm）模式下检查草稿问题

## 场景标签

 · 领域:视频创作/自动化工具

## 证据(README 行号)

> L13: **Create and edit real CapCut / JianYing projects from the terminal — or any LLM agent.**
> L94: JSON in, JSON out: every command reads and writes the local draft store directly, with no MCP server or HTTP daemon
> L105: One command installs the `capcut-edit` skill into Claude Code, Codex, Cursor, OpenCode and the other agents the `s

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/capcut-cli 星数(近 26 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 917 --> 1304
    line [1039, 1058, 1069, 1073, 1081, 949, 1138, 1148, 1158, 1179, 1184, 1194, 1204, 1219, 1230, 1232, 1236, 1244, 1248, 1251, 1254, 1260, 1263, 1264, 1272, 1272]
```

2026-10-29 1,039 → 2026-12-01 1,272（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `59b15f802974` · [字段定义](../../DATASET.md)*
