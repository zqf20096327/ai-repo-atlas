# Haruhi764/OmniCAD-Skill

⭐ 385 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Haruhi764/OmniCAD-Skill) · 个人维护 · 中文 README

**给 Codex 等 AI Agent 用的二维 CAD 自动绘图与验收技能包**

OmniCAD 是面向 AI Agent 的二维 CAD 自动绘图 Skill：Agent 按确认的工程参数生成可编辑 DXF，支持限定范围的图纸修改、差异检查与证据驱动的验收（OQA）。验收层比对几何实测值、原生尺寸、成果哈希与逐页打印对照，硬性错误不能靠评分抵消。纯 Python DXF 流程不依赖 AutoCAD；Windows 完整版 AutoCAD 用于原生 DWG 保存与 PDF 出图。明确声明不是全自动工程设计系统，交付需人工专业复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python DXF 生成与限定范围修改（move/set_text），不依赖 AutoCAD
- 证据驱动 OQA 验收：几何实测、尺寸链、成果哈希与失败场景回归测试
- Windows 完整版 AutoCAD 原生 DWG 保存与 PDF 出图
- 支持五种模型单位、专业制图配置与五类图纸验收（机械/土木/建筑等）

## 适用场景

- 让 Codex 类 Agent 按确认参数自动绘制机械或土木二维工程图
- 对已有 DXF 图纸做局部修改并用差异检查核对改动范围
- 对 AI 生成的图纸做尺寸量值与几何一致性的自动验收

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L15: OmniCAD 是我为 Codex 开发的开源 AI CAD 自动绘图 Skill，结合可编辑二维 DXF 制图、限定范围的图纸修改和证据驱动工程验收（OQA）。纯 Python DXF 工作流不依赖 AutoCAD；Window
> L87: > OmniCAD 是 AI Agent 的二维 CAD 绘图辅助技能包，不是独立的全自动工程设计系统。已知要画什么、尺寸是多少、交付什么格式时，通常更适合使用；只有模糊想法、需要 AI 自行完成专业设计时，应先补充设计方案及专业

## 星数曲线

```mermaid
xychart-beta
    title "Haruhi764/OmniCAD-Skill 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 40 --> 416
    line [71, 160, 245, 273, 291, 302, 319, 364, 385]
```

2026-11-26 71 → 2026-12-05 385（+314）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6fbb446303b6` · [字段定义](../../DATASET.md)*
