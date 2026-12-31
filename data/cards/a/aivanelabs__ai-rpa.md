# aivanelabs/ai-rpa

⭐ 14 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/aivanelabs/ai-rpa) · [官网](https://aivane.net/) · 组织维护 · 中文 README

**为 AI Agent 提供浏览器/桌面任务录制与回放的 RPA 工具**

Record & Replay 是面向 AI Agent 的自动化工具：用户在 Chrome/Edge 或 Windows/macOS 桌面应用中手工完成一次任务，之后由 Claude Code、Codex 或 Cursor 通过 skills/MCP 触发回放，回放步骤本身不消耗 AI token。提供三条路径：本地桌面录制回放、通过 AIVane Cloud MCP 从任意客户端运行已存自动化（抓取、表单、下载导出 CSV/Excel）、Android 手机自动化（beta，LAN CLI）。计划外功能（定时、webhook）需 AIVane 付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次录制、Agent 按需回放，回放步骤不消耗 token
- AIVane Cloud MCP 服务器支持从任意 OS 客户端运行云端浏览器自动化
- Android 手机自动化：Desktop 配对或 agent-android CLI over LAN
- 技能与插件可通过 npx skills / Codex marketplace 安装

## 适用场景

- 录制供应商门户下载发票，让 Agent 每天定时执行
- 从任意客户端连接 MCP 服务器做网页抓取并导出 Excel/Sheets
- 录制手机上的日历添加等原生操作并回放
- 网站改版时与 Agent 协作修复已保存的流程

## 场景标签

`浏览器自动化` `GUI 自动化` `网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Record & Replay gives AI agents browser and desktop automation: record a task once in Chrome, Edge or a Windows or m
> L45: |**① Record a task once and let my agent replay it** (Windows or macOS; Codex, Claude Code, Cursor)|`skills/record-
> L133: |`skills/`|Installable agent skills: `record-replay/` (Record & Replay with AIVane Desktop), `computer-automation/

## 星数曲线

```mermaid
xychart-beta
    title "aivanelabs/ai-rpa 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `90a5985f870a` · [字段定义](../../DATASET.md)*
