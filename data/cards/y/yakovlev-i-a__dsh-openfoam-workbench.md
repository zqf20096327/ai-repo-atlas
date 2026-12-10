# yakovlev-i-a/dsh-openfoam-workbench

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/yakovlev-i-a/dsh-openfoam-workbench) · 个人维护

**给 DeepSeek Harness 接入 OpenFOAM CFD 能力的插件**

以 DeepSeek Harness（DSH）插件形式发布的 OpenFOAM 工具集：提供 60 个 openfoam_* 工具与 16 个按需加载的技能，覆盖算例复制与编辑、网格生成（STL→blockMesh/snappy→checkMesh）、求解器克隆构建、持久化后台运行与停滞诊断、结果校验（solve_verify/mesh_verify）、离屏渲染与 VTK 导出。通过 CORE.md 常驻提示与流程化技能约束 agent 行为，工具自身执行约定而非依赖模型记忆。要求宿主 DSH >=0.2.2-rc.1 与本地 OpenFOAM 安装，经 dsh plugin add 命令安装 tarball，重启后挂载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 60 个工具覆盖算例设置、检查、网格、运行与校验
- 16 个按需加载的 SKILL.md 技能（cht、meshing、paper-reproduction 等）
- 持久化异步运行：run_solver_async 配合任务唤醒与停滞诊断
- 零配置启动：自动扫描 /opt、/usr/lib/openfoam 等路径发现 OpenFOAM 安装

## 适用场景

- 让 agent 在 OpenFOAM 上完成从算例搭建到求解校验的完整 CFD 流程
- 复现论文中的 CFD 算例并做网格无关性检查
- 同时管理 org 与 com 两个 OpenFOAM 发行版并对比结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A native **DeepSeek Harness** plugin for OpenFOAM: 60 tools and 16 on-demand
> L35: Requirements: **DSH `>=0.2.2-rc.1`** (declared as `engines.dsh`, so an older host

## 星数曲线

```mermaid
xychart-beta
    title "yakovlev-i-a/dsh-openfoam-workbench 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `aa185e72c308` · [字段定义](../../DATASET.md)*
