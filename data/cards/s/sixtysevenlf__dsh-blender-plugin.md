# sixtysevenlf/dsh-blender-plugin

⭐ 2,441 · Python · BSD-3-Clause · 推送 2026-12-05 · [GitHub](https://github.com/sixtysevenlf/dsh-blender-plugin) · 个人维护 · 中文 README

**让 AI Agent 驱动 Blender 建模渲染的 DSH 插件**

该仓库是连接 DeepSeek Harness（DSH）与 Blender 的插件：AI Agent 通过 6 个模型侧工具（会话管理、op 目录、持久 Python 内核、视口截图、作业提交、只读命令）驱动真实 Blender 会话完成建模、检查、验证与导出。工作流以 GUI 优先，无 GUI 时走无头后台作业；能力目录含 36 family / 239 op，支持事务快照回滚、装配审计修复、参数曲面与视觉验收门禁。安装需先装捆绑 addon zip，再经 npm 或源码构建接入 DSH profile。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个模型侧工具覆盖会话、执行、截图与作业，操作目录 36 family / 239 op
- GUI 优先交互 + 无头后台作业（blender_run kind=headless）双路径
- 事务快照/回滚、装配审计修复与视觉验收门禁
- 随包提供建模 skill，dsh-TUI 支持选中 chip、@ 提及与 /blender 命令

## 适用场景

- 让 AI Agent 在真实 Blender 会话中逐步建模并截图验证
- 无 GUI 服务器上提交 Blender 无头渲染/建模作业
- 对装配体做碰撞、间隙等审计并导出 GLB/FBX/OBJ
- 用声明式参数曲面规格生成可复现的网格模型

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L5: DSH × Blender connects DeepSeek Harness to Blender so an agent can build, inspect, validate, and export 3D scenes in
> L143: The plugin exposes exactly 6 model-facing tools; all planning, audit, assembly, export, and evaluation operations 

## 星数曲线

```mermaid
xychart-beta
    title "sixtysevenlf/dsh-blender-plugin 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1129 --> 2560
    line [1248, 1829, 1968, 1990, 2041, 2080, 2110, 2122, 2149, 2175, 2191, 2206, 2214, 2226, 2239, 2257, 2281, 2296, 2314, 2324, 2338, 2362, 2389, 2408, 2424, 2434, 2441]
```

2026-11-07 1,248 → 2026-12-07 2,441（+1,193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b9e3e2a89d90` · [字段定义](../../DATASET.md)*
