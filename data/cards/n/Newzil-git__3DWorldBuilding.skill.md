# Newzil-git/3DWorldBuilding.skill

⭐ 218 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Newzil-git/3DWorldBuilding.skill) · 个人维护 · 中文 README

**指导 AI agent 在 Blender 中搭建并渲染 3D 世界的工作流技能包**

以 SKILL.md 为核心的 agent 技能包，内容为工作流指令而非软件：定义从 Workbench 块状布局、EEVEE 材质到 Cycles 光线追踪的渐进渲染验证流程，配合模块化资产复用、场景健康检查脚本、质量门槛指标与人工审批护栏（重建模或付费渲染前需确认）。通过 skills CLI 安装并注册到 codex、claude-code、cursor、gemini-cli 等 agent，也可手动放入技能目录。附 Blender 4.0+ 建议与可选 blender-mcp 视口控制说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段渐进渲染验证（Workbench/EEVEE/Cycles）与基线对比
- 付费渲染与重度建模前的人工审批护栏
- 随附场景健康检查脚本，输出 datablock、实例化、纹理与修改器报告
- 含云渲染农场对比与成本估算规则参考文档

## 适用场景

- 让 AI agent 按分阶段流程在 Blender 中搭建可复用的照片级 3D 场景
- 在大规模建模或付费渲染前获得有边界的执行计划并人工确认
- 对已有 .blend 文件做无头模式场景健康检查

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: `3DWorldBuilding.skill` guides an AI agent to build, inspect, optimize, and render reusable photorealistic 3D worlds
> L14: npx skills add Newzil-git/3DWorldBuilding.skill --skill 3d-worldbuilding --agent <your-agent> --yes

## 星数曲线

```mermaid
xychart-beta
    title "Newzil-git/3DWorldBuilding.skill 星数(近 14 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 236
    line [29, 72, 87, 97, 103, 109, 144, 155, 178, 189, 210, 214, 218, 218]
```

2026-12-19 29 → 2027-01-02 218（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb7fb40c218e` · [字段定义](../../DATASET.md)*
