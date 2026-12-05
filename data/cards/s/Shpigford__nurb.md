# Shpigford/nurb

⭐ 675 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**让 AI 通过对话生成可 3D 打印零件的桌面 CAD 应用**

nurb 是一款面向 3D 打印的桌面 CAD 应用：用户用自然语言描述零件，由接入的编码 agent（Claude Code、Codex、Gemini、Cursor、Grok）生成 Python 函数形式的参数化模型，实时在 3D 视图中呈现。每次改动运行 15 条可打印性检查（悬垂、薄壁、悬空等），参数提供滑块调节，支持多色零件、文字雕刻、装配体、版本历史与打印排板，导出内嵌打印设置的 3MF。基于 OCCT 内核生成 B-rep 实体，可导出 STEP 打开于 Fusion 或 FreeCAD。提供 Apple silicon 安装包与 iPhone/iPad 配套应用；建模与检查本地运行，AI 调用需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成参数化零件，每个尺寸提供滑块，改动实时更新 3D 视图
- 15 条针对精确 B-rep 实体的可打印性规则，结论定位到具体面
- 27 个打印机配置档（Bambu Lab、Prusa、Voron、Creality、Anycubic），导出 3MF 内嵌切片设置
- 打印耗时与耗材估算驱动已安装的 Bambu Studio/OrcaSlicer/PrusaSlicer

## 适用场景

- 用对话生成并反复调整打印零件，如集尘口转接头
- 长耗时打印前生成小尺寸适配测试件
- 生成多色、带文字或装配结构的打印件并直接导出 3MF

## 场景标签

 · 领域:3D 打印/CAD 工具

## 证据(README 行号)

> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L25: The chat inside the app runs the agent you already have: Claude Code, Codex, Gemini, Cursor or Grok, on your own su

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 611 --> 680
    line [624, 616, 631, 633, 634, 635, 636, 637, 639, 645, 647, 650, 651, 654, 656, 657, 659, 665, 671, 675]
```

2026-11-02 624 → 2026-12-05 675（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f94aa1f9af9a` · [字段定义](../../DATASET.md)*
