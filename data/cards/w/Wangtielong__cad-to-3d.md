# Wangtielong/cad-to-3d

⭐ 62 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Wangtielong/cad-to-3d) · 个人维护 · 中文 README

**AI Agent Skill：CAD 平面图直出可交互 3D 建筑白模**

面向建筑与室内设计场景的 AI Agent Skill，包含通用 CAD 几何提取脚本与 Three.js 建筑画廊渲染引擎。用户将矢量 PDF/DXF/DWG 图纸放入目录，AI 编程工具按 SKILL.md 工作流生成 data/white.json，产出浏览器可访问的 3D 白模页面。内置墙体栅格提取、家具 OBB 提取、建筑类型校验、1:1 CAD 叠图核对与无头浏览器自动截图验收机制，支持平层、复式、别墅三种建筑类型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5cm 栅格墙体提取与 4cm 家具 OBB 自动提取脚本
- flat/duplex/villa 类型门禁自动拦截违规建模
- 1:1 CAD 叠图校验与自动截图验收流水线
- 内置 Three.js 渲染壳，AI 只需生成 white.json

## 适用场景

- 把 CAD 施工图快速转成给客户汇报的网页 3D 白模
- 多层户型展示层间动线与日夜灯光氛围
- 用截图红笔圈图让 AI 定向修模并复验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: 这个开源仓库是一套**开箱即用的 AI Agent Skill + 通用 CAD 几何提取脚本 + Three.js 建筑画廊白模渲染引擎**。把它装进你的 AI 编程工具，放进 CAD 图纸，就能带着 AI 分步生成一套**发个
> L26: - **建筑类型硬防呆（Typology Gate）**：原生区分 `flat`（板楼/高层平层）、`duplex`（复式/跃层）与 `villa`（独栋别墅），自动校验并杜绝给板楼平层瞎加别墅草坪/围墙/大园林；
> L42: > 同样兼容 **Cursor / Antigravity / Codex / OpenCode** 等支持 `SKILL.md` 的 AI 编程工具。

## 星数曲线

```mermaid
xychart-beta
    title "Wangtielong/cad-to-3d 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 67
    line [7, 23, 36, 43, 46, 57, 62]
```

2026-11-30 7 → 2026-12-07 62（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `174a3882d5ed` · [字段定义](../../DATASET.md)*
