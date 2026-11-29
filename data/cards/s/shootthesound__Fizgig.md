# shootthesound/Fizgig

⭐ 814 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护 · 中文 README

**面向消费级 GPU 的 LoRA 微调与修复工作台**

为多款图像/视频/音乐生成模型提供训练·微调·修复·探索的一体化工作台：支持 LoRA/LoKR 训练、损坏 LoRA 的无重训修复、按 epoch 预览挑选（LoRA Royale）、AI 自动打标（JoyCaption、WD EVA02）、Studio 渲染与注意力热图等工具。目标用户是在消费级 GPU（最低 8 GB 显存）上微调个人风格/人物/声音模型的创作者；提供 Windows/Linux 安装器、源码运行及 RunPod 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持图片、视频、声音与语音数据的 LoRA/LoKR 训练
- LoRA 修复与 LoRA Isolation 等无需重训的工具
- 内置打标模型下载与自动重新打标（JoyCaption、WD EVA02 tagger）
- 支持 RunPod 租赁 GPU 一键部署

## 适用场景

- 在消费级显卡上用个人照片训练人物/风格 LoRA
- 修复表现不佳的已训练 LoRA 而不重新训练
- 对比不同 epoch 的预览图并挑选最佳权重
- 通过 RunPod 在租用 GPU 上免安装运行

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 582 --> 835
    line [622, 629, 635, 642, 644, 651, 655, 603, 690, 714, 721, 730, 743, 748, 764, 771, 774, 776, 779, 785, 788, 799, 802, 809, 813, 814, 814]
```

2026-10-27 622 → 2026-11-29 814（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3a1512764144` · [字段定义](../../DATASET.md)*
