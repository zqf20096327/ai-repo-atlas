# hanbinhsh/SD-LoRA-Manager

⭐ 39 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hanbinhsh/SD-LoRA-Manager) · 个人维护 · 中文 README

**给本地 SD 用户整理 LoRA 模型与找回生成图的 Windows 桌面工具**

Windows 桌面应用（Qt 构建），用于整理本地 Stable Diffusion 模型与图片：扫描 .safetensors/.ckpt/.pt 模型，展示触发词、预览图与个人备注；从图片内嵌生成信息（A1111 参数及常见 ComfyUI 工作流）匹配 LoRA 和 Checkpoint，提供标签筛选图库、提示词解析与对比、WD14 批量打标生成训练集文本、模型分析等功能。Civitai 同步失败时可用 CivArchive 补充元数据。Windows 从 Releases 下载运行，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从图片内嵌生成信息匹配 LoRA 与 Checkpoint，WebUI/ComfyUI 关闭时也可浏览
- WD14 反推与批量打标生成 LoRA 训练集同名 .txt
- 大模型提示词助手可连接本地 Ollama 或 LM Studio
- 按 SHA256 查重、元数据健康检查与 CivArchive 元数据补充

## 适用场景

- 整理本地 SD 模型库，筛选收藏、补齐预览图和触发词
- 找回某次生成图片使用的提示词与参数
- 准备 LoRA 训练集时批量给图片打标
- 对比两张图的标签与参数差异

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: SD LoRA Manager 是一个 Windows 桌面应用，用来整理本地 Stable Diffusion 模型、查找用它们生成的图片，以及复用提示词。选中一个 LoRA 或 Checkpoint，就能在详情页查看触发词、预览
> L35: - **大模型提示词助手**可连接 Ollama 或 LM Studio，将选中的模型触发词、参考图和图库偏好用于生成或改写提示词。先启动本地服务，再在工具箱的大模型设置中选择后端和模型。
> L51: Windows 开发环境可使用 **Qt 6.12.1 的 MSVC 64 位套件**、CMake 和 OpenSSL 开发库。安装 Qt 时包含 Widgets、Network、Concurrent、LinguistTools 

## 星数曲线

```mermaid
xychart-beta
    title "hanbinhsh/SD-LoRA-Manager 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-07"]
    y-axis "stars" 32 --> 40
    line [33, 34, 35, 37, 38, 39, 39]
```

2026-11-07 33 → 2026-12-07 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8ad911f7000a` · [字段定义](../../DATASET.md)*
