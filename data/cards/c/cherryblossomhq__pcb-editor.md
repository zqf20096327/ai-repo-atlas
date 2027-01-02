# cherryblossomhq/pcb-editor

⭐ 27 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/cherryblossomhq/pcb-editor) · [官网](https://www.trycherryblossom.com) · 组织维护 · 中文 README

**给硬件工程师的 AI 原生 PCB 设计编辑器，支持多平台**

开源（AGPL-3.0）的原理图与 PCB 编辑器，基于 Electron/TypeScript，运行于 macOS、Windows 和 Linux，可离线使用，项目以文件形式保存在本地。用户在应用内 AI 面板中运行已有的编码代理（Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code、Goose），由代理选取元件、绘制原理图、布局布线并运行设计规则检查；每次工具调用对照网表校验，会短接网络的编辑被拒绝。支持导入 KiCad/Altium/EAGLE，导出 Gerber、BOM、STEP 等。另有浏览器版及托管代理 Sakura（Pro 计划）。当前为 beta。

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

- AI 面板运行用户已有代理，无需 API key，代理工具调用实时显示在画布
- 网表校验机制：会连接两个网络的编辑被拒绝并说明引脚与网络
- 导入 KiCad/Altium/EAGLE，导出 Gerber、钻孔、BOM、贴片文件、KiCad/Altium、Circuit JSON、STEP
- 自动布线支持网络类、逐网络线宽与细间距逃逸，含铜皮与设计规则检查

## 适用场景

- 离线在本地用 AI 代理完成从原理图到布线的电路板设计
- 导入 KiCad/Altium/EAGLE 工程修改后导出制造文件下单
- 通过代理读取数据手册、搜索并创建元件库中缺失的零件
- 团队在浏览器版共享项目协同编辑并保留版本历史

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  Open-source PCB design on your own computer, built for AI.
> L11:  Run Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code or Goose right in the app, and it picks parts,
> L54:  Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code or Goose runs in the app's AI panel, on your own plan: no acco

## 星数曲线

```mermaid
xychart-beta
    title "cherryblossomhq/pcb-editor 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 28
    line [14, 16, 18, 19, 20, 21, 22, 21, 22, 23, 26, 27, 27]
```

2026-12-04 14 → 2027-01-02 27（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dd9f4196764b` · [字段定义](../../DATASET.md)*
