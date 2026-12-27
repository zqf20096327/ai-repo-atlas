# renezander030/capcut-cli

⭐ 1,432 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/renezander030/capcut-cli) · [官网](https://renezander.com/projects/capcut-cli) · 个人维护

**供编辑与 LLM agent 驱动的剪映/CapCut 草稿命令行工具**

直接读写本地 CapCut/剪映草稿文件（draft_content.json 等）的独立 CLI，零依赖、无服务器、无需上传或 API：支持检查、创建、字幕（SRT/VTT）、配音、翻译、模板、速度音量转场等编辑，以及长视频切条成短视频。提供 CLI、类型化 JS 库、stdin JSONL 队列（对接 n8n/Make/Coze）与实验性 Wasm 只读 MCP 工具四种用法，并可将 capcut-edit 技能安装到 Claude Code/Codex/Cursor 等代理。需 Node ≥18；caption/render/translate 依赖可选的 Whisper/FFmpeg/Anthropic key。非 ByteDance 官方项目。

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

- JSON in/JSON out 直接读写本地草稿存储，输出仍可在 CapCut/剪映中编辑
- 一条命令把 capcut-edit 技能装进 Claude Code、Codex、Cursor 等代理
- capcut serve 以 JSONL 队列方式供 n8n/Make/Coze 调用
- 实验性 Wasm 组件提供零权限的只读 inspect/diff/lint 工具

## 适用场景

- 让 AI 代理生成或修改剪映/CapCut 草稿，再由人工审核渲染
- 把原始录屏切条并加字幕成短视频
- 批量为草稿导入/导出字幕、配音与多语言翻译版本

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L96: **An independent CLI for CapCut / JianYing that any LLM agent can drive — zero dependencies, no server, both namesp
> L98: JSON in, JSON out: every command reads and writes the local draft store directly, with no MCP server or HTTP daemon
> L109: One command installs the `capcut-edit` skill into Claude Code, Codex, Cursor, OpenCode and the other agents the `s

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/capcut-cli 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1247 --> 1448
    line [1263, 1264, 1272, 1274, 1285, 1288, 1295, 1297, 1313, 1323, 1336, 1342, 1350, 1356, 1362, 1373, 1380, 1390, 1397, 1403, 1405, 1410, 1416, 1421, 1423, 1428, 1432]
```

2026-11-28 1,263 → 2026-12-27 1,432（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `458e8a2cb412` · [字段定义](../../DATASET.md)*
