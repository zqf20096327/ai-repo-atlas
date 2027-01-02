# renezander030/capcut-cli

⭐ 1,458 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/renezander030/capcut-cli) · [官网](https://renezander.com/projects/capcut-cli) · 个人维护

**给剪辑者和 LLM agent 的 CapCut/剪映草稿编辑 CLI**

独立非官方的命令行工具，直接读写本地 CapCut/剪映草稿（draft_content.json 等），无上传、API、MCP 服务器或常驻进程；输出仍是可编辑轨道的项目而非成品导出。提供 CLI、零依赖 TypeScript 库、JSONL 队列 runner（对接 n8n/Make/Coze）与实验性只读 Wasm 沙箱四种用法；可一条命令将 capcut-edit 技能装入 Claude Code/Codex/Cursor 等 agent。命令覆盖字幕（SRT/VTT 导入导出、TTS 配音、翻译）、剪辑/动画、模板、特效与长视频切短视频。渲染为低清 ffmpeg 代理预览，最终导出仍在 CapCut/剪映内人工完成；caption --cloud 会将音频上传至字节跳动。需 Node ≥ 18，0.17.x 及以下版本存在已公告的安全问题。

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

- 直接读写本地草稿存储：JSON 进 JSON 出，无 API/服务器/上传
- 一条命令将 capcut-edit 技能安装进 Claude Code/Codex/Cursor 等多种 agent
- CLI、零依赖库、JSONL 队列 runner、只读 Wasm 沙箱四种使用方式
- 字幕/配音/翻译、模板、特效、长视频切短视频等命令集

## 适用场景

- 让 LLM agent 批量生成字幕并剪辑长视频为短视频
- 在终端创建可在 CapCut/剪映中继续编辑的草稿
- 通过 n8n/Coze 等 workflow 用 JSONL 任务流自动化剪辑
- 让 AI 以最小权限只读审查草稿内容与变更

## 场景标签

`语音合成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13: **Create and edit real CapCut / JianYing projects from the terminal — or any LLM agent.**
> L15: Open the result in CapCut with every track still editable. capcut-cli works directly on the local draft store: JSON
> L96: **An independent CLI for CapCut / JianYing that any LLM agent can drive — zero dependencies, no server, both namesp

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dd6b6d1c379f` · [字段定义](../../DATASET.md)*
