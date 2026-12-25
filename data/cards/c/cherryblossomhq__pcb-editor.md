# cherryblossomhq/pcb-editor

⭐ 22 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/cherryblossomhq/pcb-editor) · [官网](https://www.trycherryblossom.com) · 组织维护 · 中文 README

**本地运行的 AI 原生 PCB 设计编辑器，用编码 agent 画板**

基于 Electron 的开源原理图与 PCB 编辑器（AGPL-3.0，beta），支持 macOS/Windows/Linux，可离线工作，项目以 .json 文件保存在本地文件夹并可用 git 管理。AI 面板中运行用户已安装的编码 agent（Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code、Goose），由其选料、绘制原理图、布局布线并运行设计规则与电气检查，工具调用经网表校验、拒绝短接网络的操作。支持导入 KiCad/Altium/EAGLE，导出 Gerber、BOM、贴片文件、STEP 等。同一编辑器另有浏览器版，内置需登录 Pro 账号的 Sakura agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 面板运行本地已有的编码 agent，用自己的订阅计划，无需额外 API key
- 每次工具调用对照网表校验，可能短接网络的编辑被拒绝
- 自动布线支持网络类、每网络线宽与细间距逃逸，含铜箔铺铜与 DRC/电气检查
- 导入 KiCad/Altium/EAGLE，一键导出 Gerber/钻孔/BOM/贴片/STEP

## 适用场景

- 用自然语言描述电路需求，由 agent 完成选料、原理图、布局与布线
- 在本地离线环境以文件形式管理 PCB 项目并纳入 git
- 把 KiCad/Altium/EAGLE 设计导入后导出制板文件下单生产

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  Open-source PCB design on your own computer, built for AI.
> L54:  Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code or Goose runs in the app's AI panel, on your own plan: no acco
> L173: - **Nets are sacred.** Every tool call is checked against the netlist. An edit

## 星数曲线

```mermaid
xychart-beta
    title "cherryblossomhq/pcb-editor 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 23
    line [12, 14, 16, 18, 19, 20, 21, 22, 21, 22]
```

2026-12-03 12 → 2026-12-25 22（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `8dcc3a72ba39` · [字段定义](../../DATASET.md)*
