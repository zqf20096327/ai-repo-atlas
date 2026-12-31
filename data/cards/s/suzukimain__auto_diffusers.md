# suzukimain/auto_diffusers

⭐ 12 · Python · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/suzukimain/auto_diffusers) · 个人维护

**为 diffusers 增加从 Hugging Face 与 Civitai 搜索下载模型的能力**

一个 Python 库，扩展 diffusers 的功能：通过关键词、URL 或本地路径在 Hugging Face 与 Civitai 上搜索模型（Checkpoint、LoRA、TextualInversion、ControlNet 等类型），下载并直接加载到 pipeline，如 EasyPipelineForText2Image 与 auto_load_lora_weights。支持缓存目录、断点续传、dtype 覆盖与 API token 认证。以 pip 安装，Apache-2.0 许可，被列入 Hugging Face Diffusers Community Projects 文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Hugging Face 与 Civitai 按关键词/URL/路径搜索模型
- 搜索结果直接加载为 pipeline 并可自动加载 LoRA 与 TextualInversion
- 支持缓存、断点续传、force_download 与 token 认证
- 被列入 Hugging Face Diffusers Community Projects 文档

## 适用场景

- 为文生图 pipeline 快速查找并加载 Civitai 上的 LoRA
- 按模型类型与基础模型标签（SD 1.5/SDXL）过滤搜索结果
- 在代码中以编程方式下载 diffusers 格式或单文件 checkpoint

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: Enhance the functionality of diffusers.
> L13: * Search models from Hugging Face and Civitai.

## 星数曲线

```mermaid
xychart-beta
    title "suzukimain/auto_diffusers 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-02 12 → 2026-12-31 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f21c0927b7f0` · [字段定义](../../DATASET.md)*
