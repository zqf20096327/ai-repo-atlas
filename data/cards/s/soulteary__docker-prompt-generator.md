# soulteary/docker-prompt-generator

⭐ 1,152 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/soulteary/docker-prompt-generator) · [官网](https://soulteary.com/2023/04/05/eighty-lines-of-code-to-implement-the-open-source-midjourney-and-stable-diffusion-spell-drawing-tool.html) · 个人维护 · 中文 README

**用模型生成作图提示词的偷懒工具，支持 MidJourney、Stable Diffusion**

一个以 Docker 交付的提示词生成工具：用户直接写中文，由内置模型转换为可用的提示词文本；还支持从图片解析提示词并在此基础上二次扩展（类似 MidJourney 的 describe 功能）。依赖三个开源模型：text2image-prompt-generator、opus-mt-zh-en 翻译模型、CLIP-ViT-H-14，训练数据来自 midjourney-texttoimage 数据集。提供 CPU 与 GPU 两种镜像，构建于 Nvidia 官方 PyTorch 基础镜像；无预训练权重时可用本地替代模型做离线 CPU 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 中文输入直接生成可用的提示词文本
- 从图片解析提示词并二次扩展
- 提供 CPU 与 GPU 两种 Docker 镜像，Web UI 端口 7860
- 支持离线 CPU 验证，不下载预训练权重

## 适用场景

- 为 MidJourney 或 Stable Diffusion 生成提示词
- 用中文描述生成英文作图咒语
- 基于已有图片的提示词做二次扩展

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: > Using a Model to generate prompts for Model applications (MidJourney, Stable Diffusion, etc...)
> L11: Support writing prompts directly in Chinese, and then get prompts text that can be used for better effect generatio
> L56: - Prompt Model: succinctly/text2image-prompt-generator


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4e7008e7af5a` · [字段定义](../../DATASET.md)*
