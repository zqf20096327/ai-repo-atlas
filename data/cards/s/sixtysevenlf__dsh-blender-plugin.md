# sixtysevenlf/dsh-blender-plugin

⭐ 2,672 · Python · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/sixtysevenlf/dsh-blender-plugin) · 个人维护 · 中文 README

**让 AI agent 驱动 Blender 建模/渲染/导出的 DSH 插件**

该仓库提供 DSH（DeepSeek Harness）与 Blender 之间的连接插件：agent 可在真实 Blender 会话中检查场景、执行 Python、拍摄视口或自定义视角帧并逐步迭代；无 GUI 时通过 headless 后台作业提交脚本并回收渲染帧。核心机制包括 6 工具/36 family/239 op 的契约层、参数化曲面（相同 spec 产出相同 spec_hash）、装配审计修复与交付门控、作业队列与 profile 单写锁。要求预装 DSH、安装随包 addon（唯一支持的 agent bridge），Blender 4.2 LTS 为测试版本，5.x 尚未验证。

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

- GUI 优先交互建模 + headless 后台作业双路径
- 参考图测量、参数化曲面（spec_hash 可复现）与装配审计修复
- 交付门控：与参考图对比、缺陷注入评测、不通过即阻止交付
- dsh-TUI 集成：选中 chip、@ 提及场景对象、/blender 状态命令

## 适用场景

- 用自然语言让 agent 在 Blender 中搭建并校验 3D 场景
- 批量跑参数搜索和渲染作业而不占用 GUI 会话
- 装配体干涉检查后导出带清单的 GLB/FBX/OBJ
- 生成正交/透视参考视图和 turntable MP4 供视频模型使用

## 场景标签

 · 领域:3D 建模/Agent 工具链

## 证据(README 行号)

> L7: DSH × Blender connects DeepSeek Harness to Blender so an agent can build, inspect, validate, and export 3D scenes in
> L36: - DSH (DeepSeek Harness) installed and working.
> L38: - Blender 4.2 LTS is the tested version. Blender 4.x may work; Blender 5.x is not yet validated. GUI mode requires 

## 星数曲线

```mermaid
xychart-beta
    title "sixtysevenlf/dsh-blender-plugin 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2361 --> 2700
    line [2389, 2408, 2424, 2434, 2441, 2449, 2469, 2477, 2481, 2488, 2493, 2516, 2531, 2547, 2556, 2562, 2565, 2579, 2586, 2597, 2606, 2615, 2623, 2630, 2658, 2672, 2672]
```

2026-12-03 2,389 → 2027-01-02 2,672（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b5ac44fe319d` · [字段定义](../../DATASET.md)*
