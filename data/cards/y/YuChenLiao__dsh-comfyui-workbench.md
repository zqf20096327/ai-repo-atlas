# YuChenLiao/dsh-comfyui-workbench

⭐ 65 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/YuChenLiao/dsh-comfyui-workbench) · 个人维护 · 中文 README

**给 DSH 的 ComfyUI 工作台：让模型调用本机工作流并管理资产**

装载在 DSH 宿主上的插件，由十一条组件入口构成：资产库（筛选、对比、蒙版、批量导出）、工作流管理、标签/姿势/衣装/角色四个素材库，以及一组注册给模型调用的工具（comfyui_run/comfyui_compose/danbooru_lookup 等）。不内置生图前端，手工出图仍走 ComfyUI 原生界面；ComfyUI 进程可被插件自动拉起并在空闲后按配置回收。素材数据随包分发（Danbooru 四类标签 99372 条），本地库为空时自动回退在线查询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 把本机 ComfyUI 工作流注册为模型可调用工具（运行/批量/重跑/编辑）
- 内嵌 Danbooru 标签库（四类 99372 条，含中文名，约 1ms 本地查询）与自动镜像切换
- 姿势/衣装/角色素材库可经 comfyui_compose 组装为一次工作流调用
- 组件可逐条开关，工作流可用性由 .meta.json 的 enabled 控制

## 适用场景

- 在 DSH 对话中让模型代为提交和追踪 ComfyUI 出图任务
- 把中文描述翻译成 Danbooru tag 再拼提示词
- 按底模/方向筛选并管理本地生成产物
- 用姿势线稿或衣装参考图喂给图生图/ControlNet 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: 给 DSH 的 ComfyUI 工作台：**把本机的 ComfyUI 工作流交给模型调用**，并管理"哪些工作流对模型可用"。
> L28: |`comfyui-workbench:generate`|工具|`comfyui_workflow`、`comfyui_run`、`comfyui_run_batch`、`comfyui_rerun`、`comfyui_runs
> L30: |`comfyui-workbench:sync-wait`|工具（能力开关）|决定三个出图工具是否暴露 `wait` 参数；关掉后一律异步、面板上「同步等结果」开关一并隐藏。本身不注册工具或路由，**只能通过 `disabled

## 星数曲线

```mermaid
xychart-beta
    title "YuChenLiao/dsh-comfyui-workbench 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 71
    line [4, 6, 17, 20, 22, 23, 26, 28, 31, 32, 35, 36, 37, 38, 39, 48, 52, 54, 55, 57, 59, 62, 63, 65]
```

2026-11-01 4 → 2026-12-06 65（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3a73caa147bd` · [字段定义](../../DATASET.md)*
