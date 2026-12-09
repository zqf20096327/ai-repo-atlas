# Shpigford/nurb

⭐ 697 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**面向 3D 打印用户的对话式 CAD 应用：AI 按描述生成可打印零件**

桌面应用，用户用自然语言描述零件，接入的自有 AI 订阅（Claude Code、Codex、Gemini、Cursor、Grok）生成 Python 函数形式的 B-rep 实体模型；每次改动在实时视图中呈现，并经 15 条可打印性规则检查（悬垂、薄壁、悬空岛等）。支持参数滑块、零件文字、多色 3MF、装配体、版本历史、分享链接，导出嵌入打印设置的 3MF/STL/STEP/GLB。本地运行无需账号，设计需联网调用云端 AI。提供 Mac（Apple silicon）与 Windows 安装包，无 Linux 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成 B-rep 实体模型，基于 OCCT 内核
- 15 条可打印性规则检查，findings 定位到具体面
- 27 个打印机配置（Bambu Lab/Prusa/Voron/Creality/Anycubic）
- iPhone/iPad 配套应用可发照片/语音下单

## 适用场景

- 用自然语言生成 3D 打印零件并直接导出 3MF
- 打印前做小件配合测试并回传结果让 AI 调整
- 给零件加文字标签并做多色打印

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Tell your AI what you need printed. Watch the part take shape live. Print it.
> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L27: The chat inside the app runs the agent you already have: Claude Code, Codex, Gemini, Cursor or Grok, on your own su

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 20 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 627 --> 703
    line [633, 634, 635, 636, 637, 639, 645, 647, 650, 651, 654, 656, 657, 659, 665, 671, 675, 691, 695, 697]
```

2026-11-10 633 → 2026-12-09 697（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `922ecacfb9d7` · [字段定义](../../DATASET.md)*
