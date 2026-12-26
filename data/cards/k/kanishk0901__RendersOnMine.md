# kanishk0901/RendersOnMine

⭐ 5 · Python · 推送 2026-12-23 · [GitHub](https://github.com/kanishk0901/RendersOnMine) · [官网](https://github.com/kanishk0901/RendersOnMine/releases/latest) · 个人维护

**检查 ComfyUI 工作流能否在你的 GPU 上运行的本地工具**

提供桌面应用（Windows x64）与 Python CLI，用于判断 ComfyUI 模型或工作流 JSON 是否可能在本地 GPU 上运行：基于 4,231 条离线基准记录做估计，标注显存压力，输出 Observed success/failure、Mixed evidence 等证据等级。识别依赖文件名，仅静态解析 12 种节点类型，不支持视频工作流、API prompt 导出与 v1 图；估计仅为参考起点，不验证驱动与第三方节点。应用不扫描模型文件夹、不执行节点、不上传数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线搜索 4,231 条基准记录（含失败与 OOM 案例）
- 拖入 ComfyUI 0.4 工作流 JSON（≤8 MiB）做静态检查
- 证据分级判定：Observed/Mixed/Similar only/Unknown
- 桌面版不联网，不扫描模型文件夹或上传硬件信息

## 适用场景

- 下载模型权重前先确认显存是否够用
- 检索同款显卡（如 4060 laptop）的他人实测记录
- 整理自己的实测 runs 并在本地做对比报告

## 场景标签

 · 领域:生成式 AI/本地部署工具

## 证据(README 行号)

> L3: Check whether a ComfyUI model or saved workflow is likely to run on your GPU. Pick a model or drop a workflow JSON o
> L22: **Benchmarks** searches 4,231 records offline. Try `4060 laptop`, `5060 wan` or `3050 OutOfMemoryError`. Select a r

## 星数曲线

```mermaid
xychart-beta
    title "kanishk0901/RendersOnMine 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-25 5 → 2026-12-26 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5beca8a03fd0` · [字段定义](../../DATASET.md)*
