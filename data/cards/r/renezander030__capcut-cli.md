# renezander030/capcut-cli

⭐ 1,416 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/renezander030/capcut-cli) · [官网](https://renezander.com/projects/capcut-cli) · 个人维护

**供编辑者与 LLM agent 直接读写剪映/CapCut 草稿的 CLI**

独立的非官方命令行工具，直接读取本地剪映/CapCut 草稿文件（draft_content.json 等）进行编辑：字幕导入导出、剪辑调速、音量、转场、模板、长视频切短视频等，输出仍可在 CapCut/剪映中打开继续编辑。零依赖、无服务器、JSON 进 JSON 出，无需 CapCut API。提供 CLI、Node 库、JSONL 队列运行器三种使用方式，并可把技能安装进 Claude Code、Codex、Cursor 等 agent。翻译需 ANTHROPIC_API_KEY，caption/翻译等功能为实验性。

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

- 直接读写本地草稿 JSON，无需 API、MCP 服务器或上传（caption --cloud 例外）
- 一条命令向 Claude Code/Codex/Cursor 等 agent 安装 capcut-edit 技能
- 支持 CLI、typed Node 库、stdin JSONL 队列（n8n/Make/Coze）三种驱动方式
- 实验性 Wasm 只读工具：inspect/diff/lint 供 AI 低权限查看草稿

## 适用场景

- 让 AI agent 自动给视频加字幕并生成可继续编辑的剪映草稿
- 批量把长视频切成带样式的短视频
- 把 SRT 字幕、TTS 配音、多语言翻译整合进剪映工程
- 自动化流水线中检查与修复草稿时间线

## 场景标签

 · 领域:视频创作/自动化工具

## 证据(README 行号)

> L15: Open the result in CapCut with every track still editable. capcut-cli works directly on the local draft store: JSON
> L94: JSON in, JSON out: every command reads and writes the local draft store directly, with no MCP server or HTTP daemon
> L105: One command installs the `capcut-edit` skill into Claude Code, Codex, Cursor, OpenCode and the other agents the `s

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/capcut-cli 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1235 --> 1432
    line [1251, 1254, 1260, 1263, 1264, 1272, 1274, 1285, 1288, 1295, 1297, 1313, 1323, 1336, 1342, 1350, 1356, 1362, 1373, 1380, 1390, 1397, 1403, 1405, 1410, 1416]
```

2026-11-24 1,251 → 2026-12-23 1,416（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ad0fe0bcd34d` · [字段定义](../../DATASET.md)*
