# meshy-dev/meshy-3d-agent

⭐ 187 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/meshy-dev/meshy-3d-agent) · 组织维护

**让 AI agent 通过 Meshy CLI/API 生成 3D 资产与准备 3D 打印的技能包**

面向 Claude Code、Codex、Cursor、OpenClaw、Hermes Agent 等宿主的 SKILL.md 技能集，本身不含运行时脚本：技能驱动 npm 安装的 meshy-cli（1.2.0+）与 Meshy v2 API，可选接入 Meshy 托管 MCP 服务器。覆盖两个工作流：meshy-3d-generation（文/图生 3D、贴图、重拓扑、UV、绑定动画）与 meshy-3d-printing（多色 3MF、修复、切片）。登录用浏览器 OAuth，按账户计划与 credits 计费；本地打印处理不需账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能工作流：3D 生成（文/图转 GLB/FBX 等）与 3D 打印准备（3MF/修复/切片）
- 自动驱动 meshy-cli 安装、浏览器登录与预算控制，生成前给出 credits 估算
- 可选配合 Meshy 托管 MCP 服务器（mcp.meshy.ai），技能按宿主已有工具分流 CLI/托管工具
- 同时以 Claude 插件与 Cursor 插件形式分发，Cursor 插件附带内联预览规则

## 适用场景

- 用自然语言让 agent 把照片转成带贴图的 GLB 模型
- 准备可打印模型：缩放、多色 3MF、检测修复并交切片器
- 在 Claude Code/Cursor 中一键安装并直接对话生成 3D 资产

## 场景标签

 · 领域:3D 内容生成/创意工具

## 证据(README 行号)

> L3: Meshy skills for creating digital assets and preparing 3D prints. The skills drive
> L8: CLI; see Hosted tools. They are instructions and references only — no bundled
> L91: |meshy-3d-generation|Text/image/2D/motion, textures, remesh, conversion, sizing, UV, rigging and animation|

## 星数曲线

```mermaid
xychart-beta
    title "meshy-dev/meshy-3d-agent 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 132 --> 192
    line [137, 139, 142, 145, 148, 150, 153, 154, 155, 158, 161, 167, 169, 170, 171, 174, 175, 176, 178, 179, 183, 187, 187]
```

2026-12-03 137 → 2027-01-01 187（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `74e7ca6a6ca7` · [字段定义](../../DATASET.md)*
