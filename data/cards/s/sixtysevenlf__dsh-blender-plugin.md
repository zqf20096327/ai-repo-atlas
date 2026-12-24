# sixtysevenlf/dsh-blender-plugin

⭐ 2,597 · Python · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/sixtysevenlf/dsh-blender-plugin) · 个人维护 · 中文 README

**让 AI agent 在 Blender 中建模/检查/导出 3D 场景的 DSH 插件**

将 DeepSeek Harness（DSH）连接到 Blender 的插件：agent 可在真实 Blender 会话中查看场景、运行 Python、截取视口帧并逐步迭代建模，支持事务与门禁校验、装配审计修复、参数化曲面与参考图测量；无 GUI 时可提交无头后台作业并收集渲染帧。提供 GUI 优先、无头备用的两条路径，附随包建模 skill，支持 WSL/Windows/macOS。要求 DSH 已安装、Blender 4.2 LTS（5.x 未验证），且随包 addon 为唯一受支持的 agent 桥接。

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

- GUI 优先交互：持久 Python 内核、视口/自定义视角取帧、逐步迭代
- 无头作业模式：提交后台脚本并收集日志与渲染帧
- 装配审计与修复：碰撞/间隙/浮动件分类校验后导出 GLB/FBX/OBJ
- dsh-TUI 集成：选中 chip、@ 提及场景对象、/blender 命令

## 适用场景

- 让 AI agent 在 Blender 会话中逐步建模并自查验证
- 无显示环境下批量跑建模/渲染脚本作业
- 对装配体做碰撞与间隙审计并导出交付文件
- 从参考图测量轮廓与比例后再建模

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: DSH × Blender connects DeepSeek Harness to Blender so an agent can build, inspect, validate, and export 3D scenes in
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9b9802028ac7` · [字段定义](../../DATASET.md)*
