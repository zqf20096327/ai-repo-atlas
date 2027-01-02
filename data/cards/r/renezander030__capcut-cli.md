# renezander030/capcut-cli

⭐ 1,458 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/renezander030/capcut-cli) · [官网](https://renezander.com/projects/capcut-cli) · 个人维护

**编辑剪映/CapCut 草稿的 CLI，供编辑者与 LLM agent 使用**

非官方的 CapCut/剪映草稿编辑命令行工具：直接读写本地 draft_content.json/draft_info.json，无需上传、API、MCP 服务器或常驻进程。功能覆盖字幕导入导出、时间裁剪、变速、音量、转场、模板、长视频切条为短视频等。提供 CLI、零依赖 Node 库、stdin JSONL 队列 runner 与实验性 Wasm 只读 MCP 工具四种用法，并可通过 skills 安装器把 capcut-edit 技能装进 Claude Code、Codex、Cursor 等 agent。支持 Windows/macOS/Linux，不隶属于 ByteDance。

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

- 直接读写本地草稿 JSON，无 API/MCP 服务器依赖
- 四种用法：CLI、零依赖库、JSONL 队列 runner、实验性 Wasm 只读工具
- 一条命令为 Claude Code/Codex/Cursor 等 agent 安装 capcut-edit 技能
- 字幕、模板、变速、转场、长切短等草稿编辑命令集

## 适用场景

- 从终端创建可在剪映/CapCut 中继续编辑的真实草稿工程
- 让 LLM agent 自动完成字幕生成、翻译与长视频切条
- 批量自动化处理视频草稿流程（n8n/Make 队列）
- 在最小权限模式下让 AI 审查草稿内容

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L96: **An independent CLI for CapCut / JianYing that any LLM agent can drive — zero dependencies, no server, both namesp
> L109: One command installs the `capcut-edit` skill into Claude Code, Codex, Cursor, OpenCode and the other agents the `s
> L104: - **Queue runner** — `capcut serve` reads JSONL jobs from stdin, for n8n / Make / Coze

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/capcut-cli 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1268 --> 1475
    line [1285, 1288, 1295, 1297, 1313, 1323, 1336, 1342, 1350, 1356, 1362, 1373, 1380, 1390, 1397, 1403, 1405, 1410, 1416, 1421, 1423, 1428, 1432, 1435, 1454, 1458, 1458]
```

2026-12-03 1,285 → 2027-01-02 1,458（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1d4b5fe8093d` · [字段定义](../../DATASET.md)*
