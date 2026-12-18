# TseringYuu/anyviz

⭐ 87 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/TseringYuu/anyviz) · [官网](https://anyviz.aiware.store) · 个人维护 · 中文 README

**为编码 agent 提供数据可视化技能与模板的 npm 包**

anyviz 以 agent skill 形式发布（MIT 许可，v2.1.0），为 Claude Code、Cursor、Codex、Windsurf 等 30+ 编码 agent 提供一套可视化语法：38 个模板（图表/图谱/地图/3D/数字孪生 L1–L4）、4 个 2D 主题与 5 个 3D PBR 光照预设、6 个期刊预设（Nature/Science 等）及 13 个渲染适配器（D3、ECharts、Three.js 等）。机制上按任务路由到最小产物类型（表格/单图/出版物图/监控看板/3D 孪生），附带离线 Chrome 校验脚本与压缩英文 skill 树以减少 token 用量，输出 WCAG AA 对比度与色盲安全双编码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个模板与 13 个渲染适配器（D3/ECharts/Three.js/Matplotlib 等）
- 3D 数字孪生能力：静态 GLB + 数据驱动 InstancedMesh，附 3D 能力分级建议
- scripts/ 下的 wallboard/publication/twin 三类离线 Chrome 自动校验门
- 安装途径包括 npx skills、Claude 插件市场、llms.txt 零安装与 SHA-256 固定的 shell 安装器

## 适用场景

- 让编码 agent 生成符合出版规范的期刊图表
- 构建监控指挥大屏与运营 wallboard
- 制作物流/医院等场景的 3D 数字孪生可视化
- 为需要色盲友好与 WCAG AA 对比度的可视化输出做校验

## 场景标签

 · 领域:开发工具/数据可视化

## 证据(README 行号)

> L3:  Data visualization for AI agents
> L58: |**Deliverable Routing**|Routes each task to the minimal honest artifact: direct answer, table, single chart, publi
> L66: **One-line install via Agent Skills CLI** (Claude Code, Cursor, Codex, Windsurf, Antigravity & 30+ agents):

## 星数曲线

```mermaid
xychart-beta
    title "TseringYuu/anyviz 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-18"]
    y-axis "stars" 59 --> 89
    line [61, 62, 87]
```

2026-11-19 61 → 2026-12-18 87（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f141f1b7941e` · [字段定义](../../DATASET.md)*
