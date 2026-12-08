# Shpigford/nurb

⭐ 697 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 组织维护

**让 AI 用自然语言为你生成可打印 3D 零件的桌面 CAD 应用**

nurb 是一款面向 3D 打印的桌面应用：用户用自然语言描述零件，由用户自有订阅的 AI agent（Claude Code、Codex、Gemini、Cursor、Grok）生成参数化的 Python 零件函数，实时在本地 viewer 中显示。内置 15 条针对精确 B-rep 实体的可打印性规则、装配体碰撞检查、适配性测试件流程、多色/文字零件支持，并导出内嵌打印设置的 3MF。建模、检查与导出全部本地运行，无需账号；与 AI 对话需联网。1.0 起移除了命令行工具与 PyPI 包，改为桌面应用形态。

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

- AI 生成的每个参数对应 viewer 中的滑块，修改实时重建
- 15 条可打印性规则针对精确 B-rep 实体运行，发现项定位到具体面
- 长打印前的适配测试件流程，用户回答松紧反馈给 AI
- 基于 OCCT 内核的真 B-rep 实体，支持 STEP 导出

## 适用场景

- 用一句话让 AI 建模一个转接头或支架并直接导出 3MF 打印
- 为收纳盒等成套零件做多色打印与打印排板
- 在装配体中检查运动关节的碰撞范围后再打印

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: nurb turns the AI you already pay for into a CAD partner for 3D printing. You describe the part in plain words, the 
> L25: The chat inside the app runs the agent you already have: Claude Code, Codex, Gemini, Cursor or Grok, on your own su
> L94: You never have to read this, but for the curious: a part is a small Python function the AI writes, and its keyword 

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 625 --> 701
    line [631, 633, 634, 635, 636, 637, 639, 645, 647, 650, 651, 654, 656, 657, 659, 665, 671, 675, 691, 695, 695]
```

2026-11-08 631 → 2026-12-08 695（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ba711061723c` · [字段定义](../../DATASET.md)*
