# directedbykobyperez/ACE-Music-V1-Flash-LoRA-Trainer

⭐ 3 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/directedbykobyperez/ACE-Music-V1-Flash-LoRA-Trainer) · [官网](https://youtube.com/@directedbykobyperez) · 个人维护

**面向音乐创作者的 ACE Music V1 Flash LoRA 本地训练器**

基于 Web 界面的社区训练工具：准备歌曲数据集、为 ACE Music V1 Flash 模型训练 LoRA 适配器，并在浏览器中以相同 prompt 和 seed 对比不同 checkpoint 的渲染结果。功能含数据集管理、Faster-Whisper 歌词转录与时间轴同步、训练/验证损失曲线与 CSV/PNG 导出、内置 Studio 音乐生成。本地运行无需 Modal 账户；GPU 训练路径要求 Linux/WSL2，Windows 原生仅支持库管理模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 数据集管理、音频归一化（48kHz 立体声 WAV）与歌词转录同步
- 训练/验证损失追踪，gold 点标记最低验证损失步骤，可导出 PNG 图表与 CSV
- 内置 Studio 生成界面，支持固定 seed 对比多个 checkpoint 与适配器强度调节
- 兼容 HoppouAI /A、/B 布局的 safetensors 适配器加载与上传

## 适用场景

- 为授权使用的歌曲数据训练音乐生成 LoRA 适配器
- 在浏览器中以相同 prompt/seed 对比不同训练步骤的 checkpoint
- 用 Whisper 转录并同步歌词后准备训练数据
- 在本地或远程主机上通过端口转发运行训练服务

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L7: Prepare a song dataset, train a LoRA for the ACE Music V1 Flash language model, then compare checkpoints in a browse
> L38: For training, use Linux or Ubuntu in WSL2 with a CUDA-capable NVIDIA GPU supporting BF16, a current driver, Git, FF
> L68: 4. In Studio set a sample prompt, lyrics, duration, seed, CFG, DiT steps and adapter strength. Training has a separ

## 星数曲线

```mermaid
xychart-beta
    title "directedbykobyperez/ACE-Music-V1-Flash-LoRA-Trainer 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6f8edc2a7f66` · [字段定义](../../DATASET.md)*
