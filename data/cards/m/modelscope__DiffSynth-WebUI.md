# modelscope/DiffSynth-WebUI

⭐ 65 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/modelscope/DiffSynth-WebUI) · 组织维护 · 中文 README

**面向开发者的浏览器端 Diffusion 模型 LoRA 训练工作台**

基于 DiffSynth-Studio 构建的 WebUI 训练工作台，在浏览器内完成扩散模型 LoRA 微调全流程：图像/视频/音频数据集管理与 metadata.jsonl 维护、接入 OpenAI 兼容多模态模型批量生成或改写标注、按模型架构选择训练配方并配置 LoRA/分辨率/优化器、流式日志与 loss 曲线监控、训练结束后自动采样验证与产物下载。每次运行的完整配置被保存，可复现与重跑；训练在独立进程运行，关闭浏览器不中断。需 Node.js ≥20 构建前端，git clone 源码安装。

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

- 浏览器内完成数据集管理、标注、训练配置、监控到采样的完整 LoRA 微调流程
- 接入 OpenAI 兼容多模态模型批量生成或改写样本标注
- 每次运行保存完整配置（training_config.json/launch 命令），可复现与重跑
- 支持图像、视频、音频三类生成模型的训练，训练在独立进程运行不随页面关闭中断

## 适用场景

- 不想写训练脚本和 YAML，用界面配置 LoRA 微调任务
- 为图/视频/音频生成模型批量制作与管理训练数据集
- 训练过程中实时查看日志和 loss 曲线并下载 safetensors 产物

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L17: Run the entire diffusion LoRA fine-tuning workflow from your browser: **no training scripts, no YAML to edit, no co
> L242: Studio provides the model implementations and the training framework, while the WebUI brings the whole training wo

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-WebUI 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 58 --> 66
    line [59, 60, 61, 62, 65, 65]
```

2026-11-19 59 → 2026-12-18 65（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `278cca5d33c8` · [字段定义](../../DATASET.md)*
