# renezander030/capcut-cli

⭐ 1,295 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/renezander030/capcut-cli) · [官网](https://renezander.com/projects/capcut-cli) · 个人维护

**供终端与 LLM agent 编辑剪映/CapCut 草稿的零依赖 CLI**

非官方的独立命令行工具，直接读写本地剪映/CapCut 草稿文件（draft_content.json 等），无需 API、服务器或 MCP 守护进程。功能覆盖字幕（SRT/VTT 导入导出、caption 转写）、时间线编辑（裁剪/变速/音量/转场/遮罩）、模板、长视频切短条、场景与静音检测、多语言克隆翻译。提供 CLI、TypeScript 库、JSONL 队列 runner（对接 n8n/Make/Coze）与只读 Wasm 沙箱工具四种用法，可通过 skills 安装器或 Claude Code 插件把操作技能注入 agent。唯一联网例外是实验性的 caption --cloud 上传音频到字节跳动。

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

- 直接读写本地草稿 JSON，无上传/API/MCP 服务器，输出仍为可编辑轨道
- 提供 CLI、类型化零依赖库、JSONL 队列 runner 与只读 Wasm 沙箱四种用法
- 一条命令向 Claude Code、Codex、Cursor、OpenCode 安装 capcut-edit 技能
- 字幕/配音/翻译、模板、长视频切短与场景/静音/重拍检测

## 适用场景

- 让 AI agent 以确定性方式检查和生成剪映草稿，再由人工在剪映里审阅渲染
- 把长视频自动切成带样式字幕的短视频草稿
- 批量给视频加 SRT 字幕、配音或翻译成多语言版本

## 场景标签

`工作流自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L1: capcut-cli — the CapCut/JianYing CLI any LLM agent can drive: zero dependencies, no server, both namespaces
> L15: Open the result in CapCut with every track still editable. capcut-cli works directly on the local draft store: JSON
> L94: JSON in, JSON out: every command reads and writes the local draft store directly, with no MCP server or HTTP daemon

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/capcut-cli 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 915 --> 1329
    line [1081, 949, 1138, 1148, 1158, 1179, 1184, 1194, 1204, 1219, 1230, 1232, 1236, 1244, 1248, 1251, 1254, 1260, 1263, 1264, 1272, 1274, 1285, 1288, 1295]
```

2026-11-02 1,081 → 2026-12-05 1,295（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `91abbe1fd2b2` · [字段定义](../../DATASET.md)*
