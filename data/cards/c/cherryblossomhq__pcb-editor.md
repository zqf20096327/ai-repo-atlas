# cherryblossomhq/pcb-editor

⭐ 21 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/cherryblossomhq/pcb-editor) · [官网](https://www.trycherryblossom.com) · 组织维护 · 中文 README

**在本地运行的 AI-native PCB 设计编辑器，用编程 agent 画原理图与布线**

开源（AGPL-3.0）的原理图与 PCB 编辑器，基于 Electron，覆盖 macOS/Windows/Linux，可离线运行，项目以 .json 文件形式保存在本地文件夹。AI 面板中运行用户已有的编码 agent（Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code、Goose），agent 通过工具选取元件、绘制原理图、布局布线并自查设计规则，网表校验会拒绝可能造成短路的编辑。支持导入 KiCad/Altium/EAGLE，导出 Gerber、BOM、pick-and-place、STEP 等；内置 agent Sakura 为 Pro 计划付费功能。当前为 beta，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 面板内直接运行 6 种本地已装的编码 agent，无需 API key
- 每次工具调用对照网表校验，可能短路两个网络的编辑会被拒绝
- 自动布局与 A* 多层自动布线，支持网络类别、逐网络线宽与 BGA 扇出
- 导入 KiCad/Altium/EAGLE，导出 Gerber/钻孔/BOM/STEP 等

## 适用场景

- 用一句话描述需求让 agent 设计并布线一块电路板
- 本地离线管理以文件形式保存的 PCB 项目并与 git/Dropbox 配合
- 导入现有 KiCad/Altium/EAGLE 设计并导出打板文件
- 让 agent 修复设计规则检查告警后导出 Gerber

## 场景标签

 · 领域:电子设计自动化（EDA）

## 证据(README 行号)

> L9:  Open-source PCB design on your own computer, built for AI.
> L54:  Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code or Goose runs in the app's AI panel, on your own plan: no acco
> L152: - **Nets are sacred.** Every tool call is checked against the netlist. An edit

## 星数曲线

```mermaid
xychart-beta
    title "cherryblossomhq/pcb-editor 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-21"]
    y-axis "stars" 11 --> 22
    line [12, 14, 16, 18, 19, 20, 21, 21]
```

2026-12-03 12 → 2026-12-21 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e6ee427b3874` · [字段定义](../../DATASET.md)*
