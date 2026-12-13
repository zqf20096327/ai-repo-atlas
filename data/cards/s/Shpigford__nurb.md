# Shpigford/nurb

⭐ 710 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**把 AI 变成 3D 打印 CAD 助手的桌面应用**

nurb 是一款桌面应用，用户用自然语言描述零件，由接入的 AI agent（Claude Code、Codex、Antigravity、Cursor、Grok，使用用户自己的订阅）生成参数化的 Python 零件函数，实时在 3D 视图中呈现。每个版本运行 15 条可打印性检查（悬垂、薄壁、悬空等），尺寸需记录实测来源、禁止 AI 猜测；支持参数滑块、多色 3MF、装配体、版本历史与公开分享链接。建模与导出本地运行，AI 对话需联网；macOS/Windows/Linux 提供安装包，Windows 与 Linux 处于 beta。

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

- 15 条可打印性规则作用于精确 B-rep 实体，检查结果定位到具体面
- 基于 OCCT 内核的真 B-rep 实体建模，支持 STEP 导出
- 实测尺寸记录来源、猜测标记须人工确认后才解除
- 支持通过 Settings > Connect 让终端中的 agent 直接操作项目

## 适用场景

- 用自然语言生成并迭代 3D 打印零件
- 长时打印前先生成小尺寸配合测试件
- 生成内嵌打印参数的多色 3MF 交给切片软件

## 场景标签

 · 领域:3D打印/CAD 工具

## 证据(README 行号)

> L3: Tell your AI what you need printed. Watch the part take shape live. Print it.
> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L100: You never have to read this, but for the curious: a part is a small Python function the AI writes, and its keyword

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 19 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 630 --> 717
    line [637, 639, 645, 647, 650, 651, 654, 656, 657, 659, 665, 671, 675, 691, 695, 697, 705, 708, 710]
```

2026-11-14 637 → 2026-12-13 710（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `ae323549615b` · [字段定义](../../DATASET.md)*
