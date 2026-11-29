# modelscope/DiffSynth-WebUI

⭐ 60 · TypeScript · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/modelscope/DiffSynth-WebUI) · 组织维护 · 中文 README

**面向扩散模型训练者的浏览器端 LoRA 微调工作台**

基于 DiffSynth-Studio 构建的 WebUI，把扩散模型 LoRA 微调全流程搬进浏览器：数据集管理（图像/视频/音频、metadata.jsonl 与自定义字段）、接入 OpenAI 兼容多模态模型批量生成改写标注、按模型架构选择训练配方并可视化配置 LoRA/分辨率/epoch/优化器、训练中以流式日志与 loss 曲线监控、训练结束自动采样验证。配置全程留档可复现；训练在独立进程运行，关闭浏览器不中断。支持 19 个图像、6 个视频与 1 个音频生成模型家族。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数据集管理 + 接入 OpenAI 兼容多模态模型批量自动标注
- 按架构选择训练配方，可视化配置 LoRA、分辨率、优化器等参数
- 训练中流式日志与 loss 曲线监控，训练结束自动生成采样验证
- 每次运行的配置、命令与产物完整留档，可复现与重跑

## 适用场景

- 不想写训练脚本或 YAML，在网页里完成 LoRA 微调
- 为图像/视频/音频生成模型批量构建并标注训练数据集
- 训练过程中实时查看日志和 loss 曲线并管理 checkpoint

## 场景标签

`微调` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Built on DiffSynth-Studio
> L17: Run the entire diffusion LoRA fine-tuning workflow from your browser: **no training scripts, no YAML to edit, no co
> L242: Studio provides the model implementations and the training framework, while the WebUI brings the whole training wo

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-WebUI 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-29"]
    y-axis "stars" 56 --> 61
    line [57, 58, 57, 59, 60, 60]
```

2026-10-27 57 → 2026-11-29 60（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d522908e9929` · [字段定义](../../DATASET.md)*
