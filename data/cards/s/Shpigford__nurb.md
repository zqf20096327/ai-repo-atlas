# Shpigford/nurb

⭐ 724 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**3D 打印用户的对话式 CAD 工具：AI 按描述建模并出可打印文件**

桌面应用：用户用自然语言描述零件，接入的 AI agent（如 Claude Code、Codex、Cursor、Grok，运行在用户自己的订阅上）编写 Python 函数生成 B-rep 实体模型，实时显示于 3D 视图。内置 15 条可打印性规则检查（悬垂、薄壁、浮动岛等）、尺寸滑块、装配与碰撞检测、多色 3MF 导出、打印时间与耗材估算、27 种打印机配置文件。建模与导出全部本地运行，无需账号；设计过程需联网调用云端 AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 编写 Python 零件函数，OCCT 内核生成真实 B-rep 实体
- 15 条可打印性规则对精确实体运行，结果定位到具体面
- 3MF 导出内嵌打印设置，可直接发送到 Bambu Studio/OrcaSlicer/PrusaSlicer
- 支持装配、多色分区、配件试印测试与版本历史

## 适用场景

- 描述一个适配件（如吸尘器软管接到台锯集尘口）并直接打印
- 长打印前先打印小测试件验证配合尺寸
- 为多零件装配合成打印板并排布多份副本

## 场景标签

 · 领域:3D 打印/CAD 工具

## 证据(README 行号)

> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L31: The chat inside the app runs the agent you already have: Claude Code, Codex, Antigravity, Cursor or Grok, on your o
> L71: **Real CAD underneath.** Parts are true B-rep solids on the OCCT kernel, the same math as commercial CAD, not meshe

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 643 --> 732
    line [650, 651, 654, 656, 657, 659, 665, 671, 675, 691, 695, 697, 705, 708, 710, 713, 720, 722, 723, 725, 724, 724]
```

2026-11-21 650 → 2026-12-20 724（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `178adc10f299` · [字段定义](../../DATASET.md)*
