# vavo/TagPilot

⭐ 43 · HTML · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vavo/TagPilot) · 个人维护

**为 Stable Diffusion LoRA 训练准备打标/裁剪数据集的浏览器工具**

单文件 HTML 应用，在浏览器本地完成图像上传、触发词添加、AI 打标/配文、裁剪与重复图检测，导出含图像与 .txt 标签的 ZIP 供 kohya_ss 等训练器使用。打标可选用云端模型（Gemini/Claude/Grok/OpenAI）或本地 vLLM、DeepDanbooru、WD1.4 等后端，API key 存于浏览器本地存储，图像仅在选用 AI 打标时发送给对应服务商。可嵌入 LoRA Pilot 作为配文编辑步骤。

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

- 单文件 HTML、浏览器本地运行，无需安装服务器
- 多 AI 打标后端：Gemini/Claude/Grok/OpenAI/vLLM/DeepDanbooru/WD1.4
- 本地哈希去重、LoRA 友好比例裁剪、标签全局清理
- 可嵌入 LoRA Pilot，通过 postMessage 与宿主通信

## 适用场景

- 为 LoRA 训练整理未打标图片并批量生成标签
- 给数据集统一添加触发词后导出训练用 ZIP
- 本地 vLLM 多模态模型做离线图片配文
- 在 kohya_ss 训练前裁剪图片并清理不良标签

## 场景标签

`微调` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L17: - **AI Tagging Turbo**: Powered by Gemini 3.1 Flash Lite, Claude Sonnet 4.5, Grok 4.3, OpenAI GPT-5.4 Mini, vLLM Op
> L28: - **Privacy First**: Everything runs in your browser. API keys stay in your browser's local storage. Images are onl
> L32: No servers, no npm drama – just pure single-file HTML bliss.

## 星数曲线

```mermaid
xychart-beta
    title "vavo/TagPilot 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-11-27 42 → 2026-12-26 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6cfe81f91f8d` · [字段定义](../../DATASET.md)*
