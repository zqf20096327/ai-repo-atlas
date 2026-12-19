# Wangtielong/cad-to-3d

⭐ 136 · JavaScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/Wangtielong/cad-to-3d) · 个人维护 · 中文 README

**面向室内/建筑从业者的 CAD 图转网页 3D 白模 Agent Skill**

一套装进 AI 编程工具的 Agent Skill，包含通用 CAD 几何提取脚本与 Three.js 白模渲染壳：读取矢量 PDF/DXF/DWG 图纸，经 5cm 栅格墙体提取、家具 OBB 提取与三道自动化校验（JSON 自洽、CAD 一致性、叠图核验）后，AI 只需生成 data/white.json 即可输出浏览器可交互的多层建筑白模。支持平层/复式/别墅三种类型的自动校验，附无头 Chrome 截图验收与红笔圈图精修流程。需 Node 运行脚本，PolyForm Noncommercial 非商用许可，商用需联系作者授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 CAD 矢量直出：栅格墙体提取与家具 OBB 自动提取，支持矢量 PDF/DXF/DWG
- Typology Gate 区分 flat/duplex/villa 并自动校验类型违规
- 三道自动化硬门禁：JSON 自洽、CAD 一致性校验与 1:1 叠图检查
- 内置 Three.js 画廊渲染壳，AI 仅生成 white.json 无需写前端

## 适用场景

- 把 CAD 平面图快速转成可发给客户浏览的 3D 白模网页
- 室内设计方案汇报中展示多层空间动线与日夜灯光
- 用红笔圈图截图方式让 AI 定向修模并自动验收

## 场景标签

 · 领域:建筑设计/工程制图

## 证据(README 行号)

> L17: 这个源码公开仓库是一套**开箱即用的 AI Agent Skill + 通用 CAD 几何提取脚本 + Three.js 建筑画廊白模渲染引擎**。把它装进你的 AI 编程工具，放进 CAD 图纸，就能带着 AI 分步生成一套**
> L27: - **1:1 叠图 + 三道自动化硬门禁**：`scripts/validate_white.mjs`（JSON 自洽：越界、假窗帘、类型违规、移门出洞、楼梯编号）、`scripts/cad_check.mjs`（与 CAD 一

## 星数曲线

```mermaid
xychart-beta
    title "Wangtielong/cad-to-3d 星数(近 17 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 148
    line [7, 23, 36, 43, 46, 57, 62, 65, 88, 94, 100, 106, 109, 119, 126, 133, 136]
```

2026-11-30 7 → 2026-12-19 136（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `c69f4d2841df` · [字段定义](../../DATASET.md)*
