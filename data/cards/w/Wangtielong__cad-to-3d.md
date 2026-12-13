# Wangtielong/cad-to-3d

⭐ 100 · JavaScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/Wangtielong/cad-to-3d) · 个人维护 · 中文 README

**装进 AI 编程工具的 Skill：CAD 平面图生成可交互 3D 建筑白模**

一套 AI Agent Skill + CAD 几何提取脚本 + Three.js 渲染壳：用户把矢量 PDF/DXF/DWG 图纸放入目录，AI 按 SKILL.md 六步工作流执行墙体栅格提取、家具 OBB 提取、1:1 叠图校验与白模 JSON 生成，产出可在浏览器直接打开的交互式 3D 建筑白模页面。支持板楼平层/复式/别墅三类类型校验，附带三道自动化门禁脚本与无头 Chrome 截图验收。需搭配支持 SKILL.md 的 AI 编程工具使用，依赖 Node 运行脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 5cm 栅格墙体提取与 4cm 家具 OBB 提取脚本，从 CAD 矢量图直出几何
- 三道自动化校验：JSON 自洽、CAD 一致性比对、叠图叠加检查
- 预置 Three.js 画廊渲染壳，AI 只需生成 data/white.json 即得交互页面
- 无头 Chrome 自动截图验收与红笔圈图定向修模流程

## 适用场景

- 把室内设计 CAD 平面图转成给客户浏览的 3D 交互白模
- 汇报场景中切换日夜灯光与多层剖切展示空间关系
- 用叠图校验核对生成白模与原始 CAD 图纸的一致性

## 场景标签

 · 领域:建筑/室内设计工具

## 证据(README 行号)

> L17: 这个开源仓库是一套**开箱即用的 AI Agent Skill + 通用 CAD 几何提取脚本 + Three.js 建筑画廊白模渲染引擎**。把它装进你的 AI 编程工具，放进 CAD 图纸，就能带着 AI 分步生成一套**发个
> L25: - **纯 CAD 矢量直出（零手猜）**：内置 5 cm 栅格形态学墙体提取（`scripts/grid.mjs`）与 4 cm 家具 OBB 自动提取（`scripts/furn.mjs`），支持矢量 PDF、DXF 与 DW
> L59: 浏览器打开本地预览（`node scripts/serve.mjs`），哪里需要微调直接截图红笔圈出，AI 会定向定位坐标修复并重拍局部特写验证。

## 星数曲线

```mermaid
xychart-beta
    title "Wangtielong/cad-to-3d 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 109
    line [7, 23, 36, 43, 46, 57, 62, 65, 88, 94, 100]
```

2026-11-30 7 → 2026-12-13 100（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f5a820a77a44` · [字段定义](../../DATASET.md)*
