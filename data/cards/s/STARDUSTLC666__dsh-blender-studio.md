# STARDUSTLC666/dsh-blender-studio

⭐ 5 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/STARDUSTLC666/dsh-blender-studio) · [官网](https://www.npmjs.com/package/dsh-blender-studio) · 个人维护 · 中文 README

**DeepSeek Harness 的 Blender 插件：AI 布光设机位并批量渲染**

面向 DeepSeek Harness（DSH）宿主的 3D 工作室插件：通过 7 个结构化智能体工具驱动本机 Blender 3.6–5.x，完成 GLB 模型预览、bpy 脚本原子补丁迭代、多机位批渲、Cycles GPU 精渲与模型导出；提供三轨工作流（无头 CLI、Live Socket Bridge 直控、打开桌面 Blender 接力），并把灯光/镜头操作录制为可跨工程重放的 JSON 配方。安装需 DSH >=0.2.2-rc.3 且本机已装 Blender，插件本身不附带 Blender 二进制；自定义脚本经 13 条静态安全扫描，Live Bridge 默认关闭且仅绑定本机回环地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个智能体工具覆盖自检、工程管理、渲染导出、脚本补丁、直控与工作流录制
- 三轨架构：无头 CLI 出图 / Live Bridge 实时直控 / 打开桌面 Blender 接力
- 操作时间线自动录制，一键提炼配方并跨工程 Dry-Run 重放
- 9 个开放格式 SKILL.md 技能可复制到其他 agent CLI 复用

## 适用场景

- 在对话中让 agent 给模型布光、设机位并批量渲染多个角度
- 把调好的灯光与镜头设置存成配方，复用到下一个项目
- 在 DSH 工作台预览 GLB 模型并对比多个镜头的渲染结果
- 无头渲染静帧、MP4 动画或洁净导出 GLB/FBX/OBJ

## 场景标签

 · 领域:3D/创意工具

## 证据(README 行号)

> L5: > **给模型布光、设置机位，批量渲染同一场景的不同角度。**
> L24: `dsh-blender-studio` 为 DeepSeek Harness 提供开箱即用的 **OP-DSH 3D 工作室**、**7 个结构化智能体工具（含工作流录制与重放）**、**9 个跨平台 Blender 3.6–5

## 星数曲线

```mermaid
xychart-beta
    title "STARDUSTLC666/dsh-blender-studio 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 3, 4, 5, 5]
```

2026-12-16 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `03597f424d4b` · [字段定义](../../DATASET.md)*
