# Shpigford/nurb

⭐ 731 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**面向 3D 打印用户的对话式 CAD 建模桌面应用**

桌面应用让用户用自然语言描述要打印的零件，由用户自有的 AI agent（Claude Code、Codex、Cursor 等，运行在用户自己的订阅上）生成 Python 参数化模型，本地 OCCT 内核构建 B-rep 实体并在实时查看器中展示。内置 15 条可打印性规则检查、参数滑块、装配与运动检查、多色与文字零件、3MF 导出嵌入打印设置，支持 27 个打印机配置档案。零件数据保存在本地、无需账号，但对话设计需联网；Mac/Windows/Linux 提供安装包，Windows 与 Linux 处于 beta。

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

- 自然语言生成参数化 Python 零件，实时查看器逐次更新
- 15 条可打印性规则作用于精确 B-rep 实体，定位到具体面
- 导出 3MF 嵌入打印设置，可直连 Bambu Studio/OrcaSlicer 等
- 27 个打印机配置档案（Bambu Lab/Prusa/Voron/Creality/Anycubic）

## 适用场景

- 用对话生成并调参一个适配自家设备的转接件
- 长时打印前先打印小试装件验证配合尺寸
- 批量排布同一零件铺满打印板并导出 3MF

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Tell your AI what you need printed. Watch the part take shape live. Print it.
> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L102: You never have to read this, but for the curious: a part is a small Python function the AI writes, and its keyword

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 647 --> 738
    line [654, 656, 657, 659, 665, 671, 675, 691, 695, 697, 705, 708, 710, 713, 720, 722, 723, 725, 724, 726, 727, 731]
```

2026-11-24 654 → 2026-12-23 731（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `56b5977622aa` · [字段定义](../../DATASET.md)*
