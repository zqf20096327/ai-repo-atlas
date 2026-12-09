# anr2me/kandinsky6-sr-int8-convrot

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-11-28 · [GitHub](https://github.com/anr2me/kandinsky6-sr-int8-convrot) · [官网](https://github.com/anr2me/kandinsky6-sr-int8-convrot) · 个人维护

**为 ComfyUI 加载 Kandinsky6 视频超分 INT8 ConvRot 模型的自定义节点**

一组 ComfyUI 自定义节点，用于加载 Kandinsky 6.0 VSR 的 VAE 与 latent 上采样器，支持三种文件形态（bundle 文件夹、单文件、INT8 ConvRot 文件），加载时把 INT8 权重转换为 bf16，再交给官方 kandinsky6-sr 节点包完成推理。节点解决官方加载器的严格校验、内嵌 config 读取等问题；依赖官方节点包的内部函数名，官方包更新可能导致失效。附 Colab/Kaggle 转换笔记本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 bundle 文件夹、单文件与 INT8 ConvRot 三种模型文件形态
- 外部 config 文件优先于文件头内嵌 config，可修复损坏配置
- INT8→bf16 反量化时 GPU 显存不足自动回退 CPU
- 提供在免费 Colab/Kaggle 上运行的模型格式转换笔记本

## 适用场景

- 在 ComfyUI 中用 INT8 ConvRot 文件跑 Kandinsky 6.0 视频超分工作流
- 加载带内嵌 config 的单文件重打包模型
- 自己把 Kandinsky 6.0 VSR 模型转换为 INT8 ConvRot 并上传 Hugging Face

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Custom nodes for ComfyUI.
> L5: The nodes load the VAE and the latent upscaler of Kandinsky 6.0 VSR from three kinds of files: a bundle folder, a si
> L20: - The official node pack `kandinsky6-sr`. Install it first.

## 星数曲线

```mermaid
xychart-beta
    title "anr2me/kandinsky6-sr-int8-convrot 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d9ea634a4203` · [字段定义](../../DATASET.md)*
