# vavo/TagPilot

⭐ 43 · HTML · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vavo/TagPilot) · 个人维护

**浏览器端 LoRA 训练数据集打标/裁剪/导出工具，本地运行**

单文件 HTML 应用，在浏览器内完成 Stable Diffusion LoRA 训练集的准备：上传图片或 ZIP、自动配对已有 .txt 标签、触发词批量附加、按 LoRA 常用比例裁剪、本地哈希去重、标签统计与全局清理，最终导出含图片和 .txt 的 ZIP 供 kohya_ss 等训练器使用。打标与字幕生成可调用多种 AI 后端（云端 API 或本地 vLLM 端点、本地 DeepDanbooru/WD1.4），API key 存于浏览器 localStorage；也可独立使用而不调用任何 AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 HTML、纯客户端运行，无需安装服务器
- 多种打标后端：Gemini/Claude/Grok/OpenAI/vLLM 兼容端点/DeepDanbooru/WD1.4
- 本地哈希去重与标签流行度统计、全局删除
- 一键导出图片+标签 ZIP，适配 kohya_ss 训练流程

## 适用场景

- 为 Stable Diffusion LoRA 训练批量打标和写字幕
- 裁剪图片到 LoRA 友好比例并清理重复图
- 整理混乱的图片文件夹为可直接训练的数据集

## 场景标签

`微调` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: Tired of wrestling with folders full of untagged images like a digital archaeologist? TagPilot swoops in like a sup
> L28: - **Privacy First**: Everything runs in your browser. API keys stay in your browser's local storage. Images are onl
> L58: - Multiple AI backends: Gemini, Claude, Grok, OpenAI, vLLM OpenAI-compatible, DeepDanbooru, and WD1.4

## 星数曲线

```mermaid
xychart-beta
    title "vavo/TagPilot 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-16", "2026-12-18"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-19 41 → 2026-12-18 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `047553f9b7c6` · [字段定义](../../DATASET.md)*
