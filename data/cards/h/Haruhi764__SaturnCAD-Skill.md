# Haruhi764/SaturnCAD-Skill

⭐ 622 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Haruhi764/SaturnCAD-Skill) · 个人维护 · 中文 README

**给 Codex 等 AI Agent 用的二维 CAD 自动绘图与验收技能包**

为 Codex 类 AI Agent 提供的二维 CAD 技能包：通过 Python CLI 从参数生成可编辑 DXF，支持限定范围的局部修改（move/set_text）、同源图纸差异检查，以及基于实测几何与 manifest 对照的 OQA 验收；验收绑定成果哈希，硬性错误不能靠高分抵消。纯 DXF 流程不依赖 AutoCAD；原生 DWG/PDF 出图另需 Windows 完整版 AutoCAD 并走独立授权交付端。任务难度分 L1–L5，L4 以上为探索/超范围，需人工专业复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从参数表编译生成可编辑 DXF，支持局部修改与差异检查
- OQA 证据驱动验收：几何实测、尺寸链、文字、图框、成果哈希追溯
- 五类专业制图配置（机械/土木/建筑/食品工艺/车间布置）
- 原生 DWG/PDF 出图需 Windows 完整版 AutoCAD 并由隔离审核端授权

## 适用场景

- 根据确认好的参数让 Agent 自动绘制轴类、法兰等二维工程图
- 对已有 DXF 图纸做限定范围的局部修改并检查是否误伤其他图元
- 交付前用 OQA 自动核查标注与几何是否一致
- 在 Windows 环境下批量保存 DWG 并出 PDF

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: SaturnCAD 是我为 Codex 开发的开源 AI CAD 自动绘图 Skill，结合可编辑二维 DXF 制图、限定范围的图纸修改和证据驱动工程验收（OQA）。纯 Python DXF 工作流不依赖 AutoCAD；Wind
> L141: **Codex 用户从这里开始。**

## 星数曲线

```mermaid
xychart-beta
    title "Haruhi764/SaturnCAD-Skill 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 566 --> 623
    line [570, 586, 598, 618, 619, 619]
```

2026-12-26 570 → 2027-01-02 619（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7a6f8ae54c3b` · [字段定义](../../DATASET.md)*
