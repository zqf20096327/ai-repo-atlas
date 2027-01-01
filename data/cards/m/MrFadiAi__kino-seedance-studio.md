# MrFadiAi/kino-seedance-studio

⭐ 14 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MrFadiAi/kino-seedance-studio) · 个人维护

**自托管 AI 导演工作室：把房源照片编排生成多镜头视频导览**

自托管的 AI 导演应用：上传房源照片后，director agent 通过技能系统调用 plan_tour 生成带逐镜头成本估算的拍摄计划，经用户确认后通过 Atlas Cloud 视频模型（Seedance 等）串行渲染，再在时间线编辑器中拼接并导出 MP4，还可生成 3D 户型模型。采用 Next.js 构建，状态仅存 localStorage，单用户无鉴权设计，作者明确不建议公开部署。提供 dry-run 模式可在零积分下完成验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- director agent 按技能注入系统提示词，生成并成本估算多镜头拍摄计划
- 版本感知的模型目录排序器，无硬编码模型 id，自动兼容新模型
- dry-run 模式以本地 fixture MP4 完成全流程验证且不产生计费
- 内置时间线编辑器：裁剪、转场、字幕、配音混音、MP4 导出

## 适用场景

- 把民宿/酒店房间照片批量生成视频导览用于租房展示
- 生成房源的 15–25 秒社交媒体宣传片
- 在零积分的 dry-run 模式下先验证全流程再付费

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Bring rental listings and hotel rooms alive.** KINO is an open-source, self-hosted AI director: drop in room photo
> L45: - **Agent tools** — `render_edit` (the agent assembles finished edits itself), `inspect_take`, `reshoot_matching`, 
> L119: Client-side only (localStorage via zustand persist): workspaces, rooms, tour plans, 3D models (ids/urls/scripts on

## 星数曲线

```mermaid
xychart-beta
    title "MrFadiAi/kino-seedance-studio 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-19", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c139def1ac3f` · [字段定义](../../DATASET.md)*
