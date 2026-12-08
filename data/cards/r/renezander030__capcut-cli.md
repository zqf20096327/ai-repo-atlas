# renezander030/capcut-cli

⭐ 1,313 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/renezander030/capcut-cli) · [官网](https://renezander.com/projects/capcut-cli) · 个人维护

**让 CLI 与 LLM agent 直接编辑剪映/CapCut 草稿的工具**

独立、非官方的 Node 命令行工具，直接读取本地剪映/CapCut 草稿（draft_content.json 等），提供检查、创建、字幕导入导出、裁剪、变速、模板、长视频切条等约 40 个命令，输出仍为可编辑草稿而非成片。零内置依赖、无服务器与 API。可作为 CLI、JS 库、stdin JSONL 队列运行器使用，并提供 Claude Code 插件与 `capcut-edit` agent 技能安装器；另有实验性 Wasm 只读 MCP 工具与云端字幕转写。需 Node ≥18，部分命令依赖可选的 Whisper/FFmpeg。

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

- 直接读写本地草稿文件，无需 API、上传或 MCP 服务器
- 一条命令为 Claude Code/Codex/Cursor 等 agent 安装 capcut-edit 技能
- 四种使用方式：CLI、JS 库、JSONL 队列、实验性 Wasm 只读工具
- 字幕、配音、翻译、长视频切条等约 40 个命令

## 适用场景

- 用命令行批量剪辑剪映/CapCut 项目并保留可编辑轨道
- 让 AI agent 自动生成草稿、字幕或把长视频切成短视频
- 把录屏/口播素材经静音切分与样式化字幕生成草稿

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L92: **An independent CLI for CapCut / JianYing that any LLM agent can drive — zero dependencies, no server, both namesp
> L13: **Create and edit real CapCut / JianYing projects from the terminal — or any LLM agent.**
> L103: ### Give your agent the skill

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/capcut-cli 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1121 --> 1330
    line [1138, 1148, 1158, 1179, 1184, 1194, 1204, 1219, 1230, 1232, 1236, 1244, 1248, 1251, 1254, 1260, 1263, 1264, 1272, 1274, 1285, 1288, 1295, 1297, 1313, 1313]
```

2026-11-08 1,138 → 2026-12-08 1,313（+175）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5da349fdebef` · [字段定义](../../DATASET.md)*
