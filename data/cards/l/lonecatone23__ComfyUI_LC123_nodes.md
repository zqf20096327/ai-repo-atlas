# lonecatone23/ComfyUI_LC123_nodes

⭐ 86 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC123_nodes) · 个人维护

**ComfyUI 工作流自定义节点包：低显存优化、采样与区域提示等工具**

为 ComfyUI 提供的 164 个 Python 节点与 7 个 JS 节点的合集，覆盖画布工具（对齐、连线特效、优化报告）、LC Model Optimizer（按机器加载模型文件与加速项）、LoRA 加载、灯光与肤色处理、LUT 与调色、Prompt Builder、区域提示、采样与 sigma 曲线、开关逻辑及 CivitAI 元数据等。节点在 Settings 中提供仅 UI 层面的性能设置，部分功能（如笔记翻译）依赖 LC Vision。安装方式为源码安装，节点清单见 NODES.md。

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

- LC Model Optimizer 根据机器情况加载模型文件与加速项
- System & Model Optimization Report 实测硬件与加速项并给出模型建议
- Comfy Optimization Report 分析画布绘制耗时并输出优化清单
- 164 个 Python 节点 + 7 个 JS 节点，含画布对齐与连线特效工具

## 适用场景

- 在低显存设备上运行 ComfyUI 工作流并优化速度
- 为不同显卡挑选合适的模型文件与量化版本
- 构建区域提示和分区块出图的工作流
- 排查 ComfyUI 画布卡顿与无用节点包

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: - **Version:** 1.58.31 · **164 Python nodes** · **7 JS-only** (LC Bypasser, LC Mute, LC Groups Bypasser, LC Easy Gro
> L21: 4. LC Model Optimizer (loads the right files and speed-ups for your machine)
> L84: - **Recommended to install:** when Sage, Triton, Comfy Kitchen or llama-cpp is missing (or failed its test), links 

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC123_nodes 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 84 --> 87
    line [85, 86, 86]
```

2026-12-26 85 → 2027-01-01 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `1c42e3c92c80` · [字段定义](../../DATASET.md)*
