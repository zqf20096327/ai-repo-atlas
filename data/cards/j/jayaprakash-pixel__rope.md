# jayaprakash-pixel/rope

⭐ 3 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/jayaprakash-pixel/rope) · [官网](https://rope-ai.vercel.app) · 个人维护

**Windows 笔记本离线文生图工具：按机器硬件自动选型并预估耗时**

用 Rust 与 C 从零实现的本地文生图引擎，先探测笔记本的 CPU 指令集、内存、GPU 与磁盘速度，再规划适配的模型、分辨率、步数与解码器，并在生成前给出耗时预估；支持流式权重、逐步预览、中途暂停与改写提示词。带浏览器界面、本地 HTTP API 与 C 库。限制：仅支持 Windows 安装包（Linux 为纯 CPU 命令行），GPU 耗时预估偏差 30–60%，安装包未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 生成前探测硬件并输出运行计划与耗时预估，放不下时说明原因
- Rust/C 自研引擎，AVX2/SSE4.1 CPU 内核与 NVIDIA CUDA 后端，无 Python/PyTorch
- 支持 4 个模型家族 17 个目录模型、LoRA、4× 分块放大、自带模型文件校验
- 本地 HTTP API 与 C 库（librope）及 Python/C 示例

## 适用场景

- 无独显或低显存笔记本上离线生成 AI 图片
- 下载模型前先确认本机能否运行及耗时
- 开发者通过本地 HTTP API 集成图片生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L6: Rope reads your laptop, picks the image model that fits it, and tells you how long a picture will take — before it s
> L37: AI image tools assume a big graphics card. Most laptops don't have one — they crash with "out of memory", or run fo
> L88: Rope runs four families: **Stable Diffusion 1.x**, **Stable Diffusion 2.x** (SD-Turbo), **SDXL** (SDXL-Turbo, SDXL-

## 星数曲线

```mermaid
xychart-beta
    title "jayaprakash-pixel/rope 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3be223e69074` · [字段定义](../../DATASET.md)*
