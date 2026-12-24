# sixtysevenlf/dsh-blender-plugin

⭐ 2,606 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/sixtysevenlf/dsh-blender-plugin) · 个人维护 · 中文 README

**让 AI Agent 直连 Blender 构建与导出 3D 场景的插件**

该插件将 DSH（DeepSeek Harness）接入 Blender，使 Agent 能在真实 Blender 会话中构建、检查、验证并导出 3D 场景。默认 GUI 优先流程：启动 Blender、安装 addon 并连接后，Agent 可检查场景、在持久内核运行 Python、取视口或自定义视角帧并逐步迭代；无 GUI 时通过 headless 后台作业提交脚本并收集渲染帧。提供参考图测量、参数化曲面、装配审计修复、blockout 与转台视频输出、视觉验收门禁等工具，npm 安装为主，源码构建为开发者路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GUI 优先交互：持久内核运行 Python、视口/自定义视角取帧、单步迭代
- 无 GUI 时 headless 作业提交脚本并返回渲染帧
- 参考图测量在无比例时返回像素单位而非虚构毫米
- 装配审计：分类干涉/间隙/浮动件，应用安全修复并导出 GLB/FBX/OB

## 适用场景

- 让 Agent 在我正在查看的 Blender 会话中逐步建模并自查
- 无 GUI 环境下批量提交渲染或长任务并收集产物
- 装配清单校验与安全修复后导出带清单的模型文件
- 为 Seedance 等视频模型生成转台参考视频

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: DSH × Blender connects DeepSeek Harness to Blender so an agent can build, inspect, validate, and export 3D scenes in
> L17: - **GUI-first interactive modeling.** The agent works against the Blender session you are looking at. It can inspec
> L34: - DSH (DeepSeek Harness) installed and working.

## 星数曲线

```mermaid
xychart-beta
    title "sixtysevenlf/dsh-blender-plugin 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2223 --> 2631
    line [2257, 2281, 2296, 2314, 2324, 2338, 2362, 2389, 2408, 2424, 2434, 2441, 2449, 2469, 2477, 2481, 2488, 2493, 2516, 2531, 2547, 2556, 2562, 2565, 2579, 2586, 2597]
```

2026-11-25 2,257 → 2026-12-24 2,597（+340）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `851f8211653b` · [字段定义](../../DATASET.md)*
