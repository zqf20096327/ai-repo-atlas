# lonecatone23/ComfyUI_LC123_nodes

⭐ 85 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC123_nodes) · 个人维护

**ComfyUI 工作流的实用节点包：优化、采样、提示词与调色**

面向 ComfyUI 的自定义节点集合，当前版本含 164 个 Python 节点与 7 个纯 JS 节点。功能覆盖画布对齐与连线提示、低显存与速度优化（LC Model Optimizer 按硬件加载合适文件与加速项）、LoRA 加载、灯光/皮肤/调色/LUT、提示词构建、区域提示、采样与 sigma 曲线、开关与滑块，以及 CivitAI 元数据保存。附带 Comfy 优化报告、系统与模型优化报告、节点包使用报告三种诊断工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LC Model Optimizer 按机器配置加载合适文件与速度加速项
- 系统与模型优化报告实测硬件、加速项并给出模型文件建议（覆盖多款基础模型）
- 三种诊断报告（Comfy 优化/系统模型优化/节点包使用）支持复制与导出 CSV
- 画布工具：标尺对齐、连线发光提示、节点固定

## 适用场景

- 在低显存设备上优化 ComfyUI 工作流的加载与速度
- 排查画布卡顿与生成慢的问题
- 构建带区域提示与调色处理的工作流
- 诊断已装节点包中哪些实际未被工作流使用

## 场景标签

`图像生成` `图像视频处理` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Custom nodes for ComfyUI by lonecatone23.
> L9: - **Version:** 1.58.27 · **164 Python nodes** · **7 JS-only** (LC Bypasser, LC Mute, LC Groups Bypasser, LC Easy Gro
> L21: 4. LC Model Optimizer (loads the right files and speed-ups for your machine)


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `2aac98d64534` · [字段定义](../../DATASET.md)*
