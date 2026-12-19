# Shpigford/nurb

⭐ 724 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 个人维护

**对话式 AI CAD 应用：用自然语言生成可打印 3D 零件**

nurb 是面向 3D 打印的对话式 CAD 桌面应用：用户用自然语言描述零件，接入的 AI agent 编写 Python 函数生成 B-rep 实体模型（基于 OCCT 内核），本地实时查看器展示每次修改。内置 15 条可打印性规则检查悬垂、薄壁等，输出嵌入打印参数的 3MF，也可导出 STL/STEP/GLB。提供 Mac/Windows/Linux 安装包及 iOS/Android 伴侣应用；几何建模本地运行无需账户，AI 部分运行在云端订阅上。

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

- 接入用户已有的 AI agent（Claude Code、Codex、Cursor、Grok 等），用自己的订阅
- 15 条可打印性规则作用于精确实体，发现定位到具体面
- 基于 OCCT 的真实 B-rep 建模，支持 STEP 导出
- 长时打印前自动生成小尺寸配合测试件并记录结果

## 适用场景

- 用自然语言生成适配家里设备的连接件、支架等打印零件
- 通过滑杆和点选标注手动微调 AI 生成的零件尺寸
- 管理多零件装配项目并自动排版到打印床导出 3MF

## 场景标签

 · 领域:3D 打印/CAD 工具

## 证据(README 行号)

> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L31: The chat inside the app runs the agent you already have: Claude Code, Codex, Antigravity, Cursor or Grok, on your o
> L69: **Real CAD underneath.** Parts are true B-rep solids on the OCCT kernel, the same math as commercial CAD, not meshe

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 640 --> 732
    line [647, 650, 651, 654, 656, 657, 659, 665, 671, 675, 691, 695, 697, 705, 708, 710, 713, 720, 722, 723, 725, 724]
```

2026-11-20 647 → 2026-12-19 724（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dfa39d6798d2` · [字段定义](../../DATASET.md)*
