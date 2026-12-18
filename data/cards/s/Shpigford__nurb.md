# Shpigford/nurb

⭐ 725 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**面向 3D 打印用户的 AI 对话式 CAD 建模桌面应用**

nurb 是一款桌面应用，用户用自然语言描述零件，由接入的 AI 编写 Python 函数生成 B-rep 实体模型，实时在内置查看器中呈现。每版模型运行 15 条可打印性规则（悬垂、薄壁、悬空等）并输出定位到具体面的检查结果；支持参数滑块、点选标注、多色 3MF 导出、装配体碰撞检测、版本历史、公享链接。本地建模与导出无需账号，但对话需联网；提供 Mac/Windows/Linux 安装包及 iOS/Android 伴生应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 编写 Python 零件函数，关键词默认值即滑块参数
- 15 条可打印性规则对精确实体运行，检查结果定位到具体面
- 长耗时打印前自动生成小型配合测试件并回传结果给 AI
- 基于 OCCT 内核的 B-rep 实体，支持 STEP 导出至 Fusion/FreeCAD

## 适用场景

- 用自然语言生成适配特定设备的 3D 打印零件
- 打印前发现薄壁、悬空、易翻倒等可打印性问题
- 生成多色/带文字的 3MF 并直接在切片软件中打开
- 跨会话保留零件尺寸来源与全部历史版本

## 场景标签

 · 领域:3D 打印/CAD 工具

## 证据(README 行号)

> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L31: The chat inside the app runs the agent you already have: Claude Code, Codex, Antigravity, Cursor or Grok, on your o
> L69: **Real CAD underneath.** Parts are true B-rep solids on the OCCT kernel, the same math as commercial CAD, not meshe

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 640 --> 732
    line [647, 650, 651, 654, 656, 657, 659, 665, 671, 675, 691, 695, 697, 705, 708, 710, 713, 720, 722, 723, 725]
```

2026-11-19 647 → 2026-12-18 725（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `26378d576aa1` · [字段定义](../../DATASET.md)*
