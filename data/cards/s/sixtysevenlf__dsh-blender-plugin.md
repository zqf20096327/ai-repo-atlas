# sixtysevenlf/dsh-blender-plugin

⭐ 2,586 · Python · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/sixtysevenlf/dsh-blender-plugin) · 个人维护 · 中文 README

**让 AI agent 在 Blender 会话中建模/检查/导出 3D 场景的 DSH 插件**

DSH（DeepSeek Harness）的 Blender 插件：通过随附 addon 连接正在运行的 Blender 会话，agent 可检查场景、运行 Python、取视口/自定义角度截图并逐步迭代修改；无 GUI 时通过 headless 作业执行脚本并回收渲染帧。提供参考图测量、参数化曲面（带 spec_hash 复现）、装配审计修复、blockout/转台视频包、视觉验收门等功能。安装分 npm 路径与源码构建两条，GUI 路线必须先安装随包 addon 且不得与其他 agent bridge 共存；Blender 5.x 尚未验证。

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

- GUI 优先交互 + headless 作业双路径（blender_run 提交作业立即返回 job id）
- 参数化曲面按 spec 生成相同 spec_hash 与顶点，可复现
- 装配审计：分类碰撞/隐藏重叠/间隙/浮动件并安全修复、门禁后导出 GLB/FBX/OBJ
- dsh-TUI 集成：选中对象作上下文 chip、@ 提及场景对象、/blender 状态命令

## 适用场景

- 让 agent 在我正在看的 Blender 会话里逐步建模并自查渲染
- 无显示器环境下批量跑建模/渲染作业并回收结果
- 对装配体做碰撞与间隙审计后导出带清单的模型
- 为视频生成模型（如 Seedance）产出转台 MP4 参考包

## 场景标签

 · 领域:3D 建模/AI agent 工具链

## 证据(README 行号)

> L5: DSH × Blender connects DeepSeek Harness to Blender so an agent can build, inspect, validate, and export 3D scenes in
> L100: 2. **Developer path:** clone the repository and build it. `lib/` is a build artifact and is not committed, so a fr

## 星数曲线

```mermaid
xychart-beta
    title "sixtysevenlf/dsh-blender-plugin 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2205 --> 2620
    line [2239, 2257, 2281, 2296, 2314, 2324, 2338, 2362, 2389, 2408, 2424, 2434, 2441, 2449, 2469, 2477, 2481, 2488, 2493, 2516, 2531, 2547, 2556, 2562, 2565, 2579, 2586]
```

2026-11-24 2,239 → 2026-12-23 2,586（+347）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e209455612a1` · [字段定义](../../DATASET.md)*
