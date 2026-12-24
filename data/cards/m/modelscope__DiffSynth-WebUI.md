# modelscope/DiffSynth-WebUI

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/modelscope/DiffSynth-WebUI) · 组织维护 · 中文 README

**浏览器中完成扩散模型 LoRA 微调全流程的训练 WebUI**

基于 DiffSynth-Studio 构建的开源训练 WebUI，用户在浏览器中完成数据集管理、AI 自动打标、LoRA 训练配置、实时监控与训练后采样，无需编写脚本或编辑 YAML。每次运行完整保存配置以支持复现与重跑；训练在独立进程中运行，关闭浏览器不中断任务。安装需 Node.js ≥ 20 并通过 pip 安装本仓库（内含完整 DiffSynth-Studio 代码）。支持图像、视频、音频三类生成模型的训练。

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

- 浏览器内完成数据集→打标→配置→监控→采样的完整 LoRA 训练流程
- 连接任意 OpenAI 兼容多模态模型进行批量自动打标
- 训练在独立进程运行，关闭浏览器不中断，可重跑与复现配置
- 支持图像/视频/音频生成模型的 LoRA 训练与训练后采样

## 适用场景

- 为图像生成模型训练 LoRA 而不想写训练脚本
- 批量管理训练数据集并自动生成/改写样本描述
- 在网页中实时查看训练日志与 loss 曲线并下载 safetensors

## 场景标签

`微调` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An Open-Source Training WebUI for Diffusion Models**
> L19: Run the entire diffusion LoRA fine-tuning workflow from your browser: **no training scripts, no YAML to edit, no co
> L243: DiffSynth-WebUI and DiffSynth-Studio are maintained by the same team:
> L244: Studio provides the model implementations and the training framework, while the WebUI brings the whole training wo

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-WebUI 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 59 --> 69
    line [60, 61, 62, 65, 66, 68, 68]
```

2026-11-25 60 → 2026-12-24 68（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9cad7ec2bdeb` · [字段定义](../../DATASET.md)*
