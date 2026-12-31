# Tomsabay/abaqus_agent

⭐ 33 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Tomsabay/abaqus_agent) · [官网](https://tomsabay.github.io/abaqus_agent/) · 个人维护 · 中文 README

**面向 Abaqus 工程师的 AI 有限元仿真工作台**

以 YAML spec 描述 Abaqus 模型，经通用 dispatch 调用 Abaqus CAE API 完成建模、网格、求解，并用 expect 检查层与验证 gate 拒绝可疑结果。提供 Studio Web 界面：STEP CAD 自动仿真、Three.js 交互式应力 HTML、非收敛多轮自修复、自主重量优化。通过 MCP 服务器接入 Cursor/Claude Code。安装方式为 git clone 源码 + pip。求解依赖本机 Abaqus 许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STEP CAD 导入后自动完成网格与求解，输出安全系数判定与 Word 报告
- 7 类静默失败防护与自动修复，非收敛诊断支持 30+ 已知模式
- MCP 服务器提供 8 个工具供 Cursor/Claude Code 调用
- Physics Contracts 与 Simulation Diff 对运行结果做可复现校验

## 适用场景

- 把 SolidWorks/CATIA 导出的 STEP 零件直接送到 Abaqus 求解
- 诊断并修复不收敛的 .inp/.msg 案例
- 团队对仿真结果做契约校验与基线 diff
- 在浏览器里查看零 Abaqus 依赖的 3D 应力 HTML

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: ### **"FSD for FEA": Arbitrary `.step` CAD Auto-Simulation, Interactive 3D ODB Stress HTML, Multi-Round Non-Converg
> L115: spec dialect that describes `parts`, `assembly`, `interactions`, `steps` and
> L126: `getattr(part, "BaseSolidRevolve")(**kwargs)` does the rest. Abaqus exposes 292

## 星数曲线

```mermaid
xychart-beta
    title "Tomsabay/abaqus_agent 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-18", "2026-12-26", "2026-12-31"]
    y-axis "stars" 28 --> 34
    line [29, 31, 32, 33, 33]
```

2026-12-01 29 → 2026-12-31 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6a34687aa18b` · [字段定义](../../DATASET.md)*
