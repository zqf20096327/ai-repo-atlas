# Kai-Jungsthoefel/SOMA

⭐ 638 · TypeScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Kai-Jungsthoefel/SOMA) · [官网](https://somacad.app/) · 个人维护

**与 AI 代理协作设计参数化 3D 模型的桌面 CAD 应用**

SOMA 是一款桌面应用，用户用自然语言、语音或草图照片描述零件，代理生成 CadQuery Python 代码，SOMA 负责构建并在 3D 视图中实时重建模型。内置 SOMA AI 聊天代理，也可在应用内终端运行 Claude Code、Codex CLI 等外部 CLI 代理，或通过 MCP 让外部代理直接驱动 SOMA。面向需要结构件的 makers/tinkers，无需掌握 CadQuery。安装包内置 Python、CadQuery、Git 与 CalculiX；FEM 分析依赖 CalculiX。按 GPLv3+ 发布，SOMA 免费但 SOMA AI 需订阅或 API key 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理生成 CadQuery Python 代码，每次修改自动重建 3D 模型
- 内置 SOMA AI，也支持 Claude Code/Codex CLI 等 CLI 代理与 MCP 外部代理
- 提供 soma build/analyze/render 命令行工具与 AGENTS.md 项目规则
- FEM 强度分析（CalculiX）、过悬/壁厚检查，导出 STEP/STL/3MF/DXF

## 适用场景

- 为 Raspberry Pi 等项目描述并生成外壳、支架、固定件
- 3D 打印前做过悬、壁厚与 FEM 强度检查
- 导出 STL/3MF 或技术图纸（PDF/DXF）用于打印与加工

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: You tell the agent what you need. It writes the model as Python code with CadQuery, SOMA builds it and shows the res
> L13: A CAD program where the AI does the CAD and you are the designer. SOMA brings together the three parts this needs: 
> L17: SOMA brings its own agent, SOMA AI: a chat next to the model, no coding agent needed. Describe the part in your own

## 星数曲线

```mermaid
xychart-beta
    title "Kai-Jungsthoefel/SOMA 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 479 --> 650
    line [493, 494, 496, 498, 501, 533, 564, 571, 576, 579, 582, 588, 590, 591, 594, 598, 603, 609, 615, 618, 628, 630, 633, 636]
```

2026-11-19 493 → 2026-12-18 636（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e9fc44829759` · [字段定义](../../DATASET.md)*
