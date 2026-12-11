# Shpigford/nurb

⭐ 705 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**面向3D打印用户的对话式CAD：AI建模并校验可打印性**

一款桌面应用，用户用自然语言描述零件，接入的 AI agent（Claude Code、Codex CLI、Cursor 等用户自有订阅）生成 Python 参数化函数建模，本地 OCCT 内核构建 B-rep 实体；每次修改经 15 条可打印性规则检查后在实时查看器中呈现，支持滑块调参、点选标注、装配、多色与文字刻印，导出内嵌打印设置的 3MF，并可直连 Bambu Studio/OrcaSlicer/PrusaSlicer。提供 Mac/Windows/Linux 安装包与 iOS/iPadOS 配套应用，1.0 起弃用命令行与 PyPI 包。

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

- 自然语言描述零件，AI 写 Python 参数函数建模，参数自动映射为滑块
- 15 条可打印性规则对精确实体检查，发现定位到具体面
- 超过 1 小时长打印前自动生成小尺寸适配测试件并回收结果
- 27 个打印机档案，3MF 内嵌切片设置，一键发送到主流切片器

## 适用场景

- 为台锯集尘口等日常物件快速生成可打印适配件
- 打印前自动检查悬垂、薄壁、倾倒等可打印性问题
- 管理多零件项目、装配体与打印排版
- 与 Bambu Studio/OrcaSlicer/PrusaSlicer 工作流衔接

## 场景标签

 · 领域:3D打印/CAD 工具

## 证据(README 行号)

> L3: Tell your AI what you need printed. Watch the part take shape live. Print it.
> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L96: You never have to read this, but for the curious: a part is a small Python function the AI writes, and its keyword 

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 628 --> 712
    line [635, 636, 637, 639, 645, 647, 650, 651, 654, 656, 657, 659, 665, 671, 675, 691, 695, 697, 705, 705]
```

2026-11-12 635 → 2026-12-11 705（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `1985337a3cc0` · [字段定义](../../DATASET.md)*
