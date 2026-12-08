# YuChenLiao/dsh-comfyui-workbench

⭐ 68 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/YuChenLiao/dsh-comfyui-workbench) · 个人维护 · 中文 README

**给 DSH 宿主的 ComfyUI 工作台插件：工作流可被模型调用**

以 DSH 插件形式装载，包含十二个独立可开关的组件：资产库、工作流管理、素材库（个人素材/外观图鉴/衣装/姿势/角色）、标签库、ComfyUI 终端五个面板，以及 comfyui_run、comfyui_rerun、comfyui_compose、danbooru_lookup 等十余个模型可调用工具。把本机 ComfyUI 工作流暴露给宿主模型，管理哪些工作流对模型可用；内置 99372 条 Danbooru 本地标签索引（含中文名），支持自动拉起 ComfyUI 进程与空闲回收。安装依赖 dsh 宿主与本机 ComfyUI 服务。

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

- 把本机 ComfyUI 工作流注册为模型可调用工具（run/batch/rerun/compose）
- 99372 条 Danbooru 标签本地 2-gram 索引，单次查询约 1ms，可联网兜底
- 五大顶层面板：资产库、工作流管理、素材库、标签库、ComfyUI 终端
- 十二个组件可逐条开关，服务可自动拉起与空闲回收

## 适用场景

- 在 DSH 对话中让模型直接调用本机 ComfyUI 工作流出图
- 把名字自动转成 Danbooru tag 以补全提示词
- 统一管理生图资产与素材库，无需另装生图前端

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: 给 DSH 的 ComfyUI 工作台：**把本机的 ComfyUI 工作流交给模型调用**，并管理"哪些工作流对模型可用"。
> L29: |`comfyui-workbench:generate`|工具|`comfyui_workflow`、`comfyui_run`、`comfyui_run_batch`、`comfyui_rerun`、`comfyui_runs
> L62: |`baseUrl`|ComfyUI 地址，默认 `http://127.0.0.1:8188`|

## 星数曲线

```mermaid
xychart-beta
    title "YuChenLiao/dsh-comfyui-workbench 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 12 --> 73
    line [17, 20, 22, 23, 26, 28, 31, 32, 35, 36, 37, 38, 39, 48, 52, 54, 55, 57, 59, 62, 63, 65, 68, 68]
```

2026-11-08 17 → 2026-12-08 68（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b2e1aa41d33b` · [字段定义](../../DATASET.md)*
