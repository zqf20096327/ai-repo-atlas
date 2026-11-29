# UNfukashigi/Anima-LoRA-Factory

⭐ 90 · Apache-2.0 · 推送 2026-10-29 · [GitHub](https://github.com/UNfukashigi/Anima-LoRA-Factory) · 个人维护

**无需编程知识的 Anima 扩散模型 LoRA 训练 GUI 工具**

为下一代图像生成模型 Anima 提供 LoRA 训练的 Windows GUI 工具，无需编程知识即可操作。start.bat 一键自动安装训练引擎 sd-scripts 与适配硬件的 PyTorch；内置 WD14 Tagger 自动打标与可视化标签编辑器，进度条实时显示训练状态，自动保存最近 30 次训练配置，支持 2.9B 模型训练、训练后自动转换为 ComfyUI 可用格式，并提供长时训练完成后自动关机选项。需下载模型文件并指定路径后开始训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- start.bat 全自动环境搭建（sd-scripts + 按硬件匹配 PyTorch）
- 原生支持 NVIDIA RTX 50 系列 Blackwell/sm_120，自动检测 CUDA 错误并配置 CUDA 13.0 环境
- 内置 WD14 Tagger 自动打标与可视化标签编辑器，支持触发词
- 训练完成后自动转换为 ComfyUI 可用格式

## 适用场景

- 没有编程经验也想为 Anima 模型训练 LoRA
- 在 RTX 50 系列显卡上训练插画/漫画风格 LoRA
- 批量给训练图片打标签并管理触发词
- 把训练好的 LoRA 直接接入 ComfyUI 工作流

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Anima LoRA Factory は、次世代画像生成モデル Anima の LoRA 学習を、プログラミングの知識なしで誰でも簡単に行えるように設計された GUI ツールです。 特に最新の NVIDIA RTX 50シリーズ (
> L23: start.bat を実行するだけで、必要な学習エンジン (sd-scripts) やハードウェアに最適な PyTorch を自動的にセットアップします。

## 星数曲线

```mermaid
xychart-beta
    title "UNfukashigi/Anima-LoRA-Factory 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-29"]
    y-axis "stars" 83 --> 91
    line [84, 86, 84, 86, 87, 88, 89, 90, 90]
```

2026-10-27 84 → 2026-11-29 90（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6953a6845396` · [字段定义](../../DATASET.md)*
