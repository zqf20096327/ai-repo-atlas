# andyngdz/exogen

⭐ 10 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/andyngdz/exogen) · [官网](https://exogenart.com) · 个人维护

**本地离线运行 Stable Diffusion 生成 AI 图片的桌面应用**

ExoGen 是一个隐私导向的桌面应用，用户从 HuggingFace 浏览并下载 Stable Diffusion 模型，在本地完成文本到图片生成，全程离线、不经云端。功能包括 LoRA 加权应用、Real-ESRGAN 高分辨率放大、实时进度显示、风格预设、生成历史、GPU/RAM 内存配置可视化。前置条件为 CUDA（Nvidia GPU 加速）、8GB 起内存与 30GB 以上磁盘。提供 Windows/macOS/Linux 安装包；开发侧为 Next.js + Electron 前端加独立 Python 后端，用 pnpm 与 uv 管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 HuggingFace 浏览并下载 Stable Diffusion 模型，完全本地离线生成
- LoRA 支持可调权重，Real-ESRGAN 等 AI 放大（Hires.fix）
- 根据硬件能力推荐模型，GPU/RAM 内存分配可视化配置
- 采样方法、种子控制、批量生成等高级参数

## 适用场景

- 在自己电脑上离线生成 AI 图片而不上传数据到云端
- 用 LoRA 生成特定风格或角色图像
- 按本机硬件配置选择并加载合适的扩散模型

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: > A desktop application for generating AI images locally using Stable Diffusion models from HuggingFace
> L11: ExoGen is a privacy-focused desktop application that lets you generate AI images completely offline on your own mac
> L23: - 🎨 **AI Image Generation** - Create images from text prompts using Stable Diffusion models

## 星数曲线

```mermaid
xychart-beta
    title "andyngdz/exogen 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b85373d77489` · [字段定义](../../DATASET.md)*
