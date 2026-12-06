# Shpigford/nurb

⭐ 691 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**让 AI 用自然语言为你建模可打印的 3D 零件**

一款面向 3D 打印的桌面 CAD 应用：用户用自然语言描述零件，由自带订阅的编码代理（Claude Code、Codex、Gemini、Cursor、Grok）生成 Python 部件函数进行建模；每个改动在实时查看器中呈现，并按 15 条可打印性规则对精确 B-rep 实体做检查。支持参数滑块、部件文字与多色、装配体、版本历史、尺寸来源记录、适配测试件，导出内嵌打印设置的 3MF 并可直连 Bambu Studio/OrcaSlicer/PrusaSlicer。建模、检查、导出全部本地运行，无需账号；对话侧的 AI 运行在云端，需联网。提供 Apple silicon 安装包及 iPhone/iPad 伴侣应用。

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

- 对话驱动的参数化建模：每个维度提供滑块，零件源码为带参数的 Python 函数
- 15 条可打印性规则基于 OCCT 精确实体检查，发现项标注到具体面
- 导出内嵌打印设置的 3MF，驱动已安装切片器给出时间与耗材估算
- 提供 27 个打印机配置档，支持 Bambu Lab/Prusa/Voron/Creality/Anycubic

## 适用场景

- 用自然语言生成缺角补件、转接头等家用打印零件
- 打印长时零件前先生成关键配合点的适配测试件
- 把照片或 PDF 里的真实尺寸交给 AI 识别以贴合实物
- 管理多个相关零件的项目、装配体与打印排版

## 场景标签

 · 领域:3D 打印/CAD 工具

## 证据(README 行号)

> L3: Tell your AI what you need printed. Watch the part take shape live. Print it.
> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L63: **Real CAD underneath.** Parts are true B-rep solids on the OCCT kernel, the same math as commercial CAD, not meshe

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 20 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 609 --> 698
    line [616, 631, 633, 634, 635, 636, 637, 639, 645, 647, 650, 651, 654, 656, 657, 659, 665, 671, 675, 691]
```

2026-11-06 616 → 2026-12-06 691（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `1bb376020150` · [字段定义](../../DATASET.md)*
