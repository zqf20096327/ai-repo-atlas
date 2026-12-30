# Hakuboku5555/ComfyUI-ExperimentGuard

⭐ 5 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Hakuboku5555/ComfyUI-ExperimentGuard) · 个人维护 · 中文 README

**本地对比 ComfyUI 工作流并校验实验变更的工具**

独立桌面应用（非 ComfyUI 自定义节点），用于对比修改前后的 ComfyUI 工作流：读取 API JSON 或含 prompt 元数据的 PNG，用户设置哪些参数允许变化、哪些必须变化，应用按节点 ID 匹配并标记额外变更（如 CFG 意外改动），导出 PASS/FAIL 的离线 HTML 与 JSON 报告并保留报告历史。完全本地运行，不生成图像、不运行 ComfyUI、不上传文件。提供 Windows x64 便携版（自带 Python 与 Qt），源码以 MIT 许可发布，界面支持英文与简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取含 API prompt 元数据的 PNG 或 API JSON 进行工作流对比
- 按 Allow/Require 规则判定变更并输出 PASS/FAIL
- 导出离线 HTML/JSON 报告，报告历史可在无原始工作流时重开
- 便携版自带 Python 与 Qt，数据留在本地

## 适用场景

- 改种子等参数前确认没有其他隐藏变更破坏实验
- 对比两个 ComfyUI 输出 PNG 的工作流差异
- 导出并留存实验校验报告用于复现记录

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: **ComfyUI Workflow Diff & Experiment Validation**. An independent, unofficial desktop app, not a ComfyUI custom node
> L39: PASS means the **recorded workflow changes** fit your rules. It does not certify model weights, the software enviro
> L41: Inputs stay on your computer. The app does not run ComfyUI, upload files, or fetch models. Exported reports retain 

## 星数曲线

```mermaid
xychart-beta
    title "Hakuboku5555/ComfyUI-ExperimentGuard 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-26 5 → 2026-12-30 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f78f1a4a5dda` · [字段定义](../../DATASET.md)*
