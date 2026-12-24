# renezander030/capcut-cli

⭐ 1,423 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/renezander030/capcut-cli) · [官网](https://renezander.com/projects/capcut-cli) · 个人维护 · 中文 README

**驱动 LLM agent 直接编辑剪映/CapCut 草稿的 CLI**

非官方命令行工具：直接读写本地 CapCut/剪映草稿 JSON（draft_content.json/draft_info.json），提供字幕（SRT/VTT 导入导出、云端语音识别）、配音、翻译、剪辑动效、模板、长视频切条为短视频等命令；输出保持可编辑轨道而非扁平导出。可通过 CLI、Node 库、JSONL 队列、Wasm 只读工具四种方式使用，并提供可安装到 Claude Code 等编码 agent 的技能与插件。依赖 Node ≥ 18，无 API/服务器需求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读写本地剪映/CapCut 草稿 JSON，无需 API、MCP 服务器或上传
- 提供 capcut-edit 技能一键安装到 Claude Code/Codex/Cursor 等 agent
- 命令覆盖字幕、配音、翻译、模板、长视频切条、智能抠像等
- 实验性 Wasm 只读工具让 AI 检查草稿且无文件系统/网络等能力

## 适用场景

- 让 AI agent 以对话方式自动剪辑视频并生成可继续编辑的草稿
- 批量给长视频加字幕、配音、翻译并切条成短视频
- 用 JSONL 队列把草稿生成接入 n8n/Make/Coze 自动化流水线

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: **Create and edit real CapCut / JianYing projects from the terminal — or any LLM agent.**
> L98: JSON in, JSON out: every command reads and writes the local draft store directly, with no MCP server or HTTP daemon
> L109: One command installs the `capcut-edit` skill into Claude Code, Codex, Cursor, OpenCode and the other agents the `s

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/capcut-cli 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1238 --> 1437
    line [1254, 1260, 1263, 1264, 1272, 1274, 1285, 1288, 1295, 1297, 1313, 1323, 1336, 1342, 1350, 1356, 1362, 1373, 1380, 1390, 1397, 1403, 1405, 1410, 1416, 1421]
```

2026-11-25 1,254 → 2026-12-24 1,421（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5e092524782a` · [字段定义](../../DATASET.md)*
