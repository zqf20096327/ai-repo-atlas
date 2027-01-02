# perfectgf/lora-dataset-studio

⭐ 615 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/perfectgf/lora-dataset-studio) · [官网](https://perfectgf.github.io/lora-dataset-studio/) · 组织维护

**本地 AI 图像视频工作室：建数据集并训练 LoRA**

浏览器操作、ComfyUI 驱动的本地工作室：从一张照片生成变体构建训练数据集、批量配字幕、去背景、放大、生成视频片段，并内置 AI Toolkit/Fizgig 训练 LoRA、对比 checkpoint。含 16 个公开插件与会员插件，部分标注 member 的功能需会员。GitHub 下载版支持 AI Toolkit 训练，非商业用途免费。支持发布到 Hugging Face/Civitai，可租用 GPU 训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从一张人像生成缺失视角构建 LoRA 数据集（Dataset Forge，本地或经 Gemini/ChatGPT/OpenRouter）
- 内置 AI Toolkit/Fizgig 两种训练器，浏览器内训练并按同 prompt/seed 对比 checkpoint
- 图像编辑链：去背景、SeedVR2 放大修复、Krea 2 Edit 换装换光照
- 照片转视频（MiniMax H3，最长 15 秒）与视频数据集（beta）

## 适用场景

- 为自己的照片训练角色 LoRA 并比较不同版本
- 批量整理大文件夹、筛选去重并生成训练用 .txt 字幕
- 单张人像换视角、去背景、生成视频片段
- 把训练好的数据集/模型发布到 Hugging Face 或 Civitai

## 场景标签

`图像生成` `微调` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **Create and edit images, train your own LoRAs and make videos from your photos in one local AI studio.**
> L74: - **AI Toolkit** trains characters, styles, concepts and sliders from your browser for Krea 2, FLUX.1, FLUX.2 Klein

## 星数曲线

```mermaid
xychart-beta
    title "perfectgf/lora-dataset-studio 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 389 --> 635
    line [409, 410, 413, 415, 418, 423, 431, 441, 445, 447, 457, 463, 467, 468, 474, 476, 481, 484, 487, 567, 613, 615, 615]
```

2026-12-03 409 → 2027-01-02 615（+206）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `275257654234` · [字段定义](../../DATASET.md)*
