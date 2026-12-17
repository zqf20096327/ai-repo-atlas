# meshy-dev/meshy-3d-agent

⭐ 161 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/meshy-dev/meshy-3d-agent) · 组织维护

**让 AI agent 驱动 Meshy CLI 生成 3D 资产与准备 3D 打印的技能包**

为 Claude Code、Codex、Cursor、OpenClaw、Hermes Agent 等宿主提供的 agent 技能集，包含 meshy-3d-generation 与 meshy-3d-printing 两个工作流，以指令与参考文档形式驱动 Meshy CLI 1.x 与 Meshy v2 API，本体不含运行时脚本。覆盖文本/图像转 3D、纹理、重拓扑、骨骼绑定动画，以及白模、多色 3MF、模型修复与切片器对接。需要付费 Meshy 计划（Pro 及以上），生成消耗 Meshy 积分；本地打印预处理无需账号。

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

- 两个 SKILL.md 工作流：3D 生成与 3D 打印准备
- 浏览器 OAuth 登录，无 API key（Creative Lab 打印品除外）
- 支持 Claude Code/Cursor/Codex 目录安装与 Cursor 插件形式
- 写盘限定在工作区边界内，不覆盖已有文件

## 适用场景

- 用自然语言让 agent 把照片转成带纹理的 GLB 模型
- 准备可打印的多色 3MF 并调用切片器
- 批量生成 LOD、格式转换与尺寸调整

## 场景标签

 · 领域:3D 内容生成/agent 技能

## 证据(README 行号)

> L3: Meshy skills for creating digital assets and preparing 3D prints. The skills drive
> L6: and reading what it prints. They are instructions and references only — no bundled runtime scripts.
> L74: |meshy-3d-generation|Text/image/2D/motion, textures, remesh, conversion, sizing, UV, rigging and animation|

## 星数曲线

```mermaid
xychart-beta
    title "meshy-dev/meshy-3d-agent 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 108 --> 165
    line [112, 115, 118, 122, 123, 127, 129, 133, 134, 137, 139, 142, 145, 148, 150, 153, 154, 155, 158, 161]
```

2026-11-18 112 → 2026-12-17 161（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `536ccf86afb5` · [字段定义](../../DATASET.md)*
