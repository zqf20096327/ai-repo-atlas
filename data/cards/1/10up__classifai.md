# 10up/classifai

⭐ 716 · PHP · GPL-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/10up/classifai) · [官网](https://classifaiplugin.com) · 组织维护

**为 WordPress 站点接入云 AI 服务的插件**

面向 WordPress 网站的插件，把 OpenAI、Azure AI、Gemini、IBM Watson 等云服务以及本地 Ollama/Stable Diffusion 接入内容工作流，覆盖摘要、标题、全文起草、图像生成、音频转录、语音朗读、评论审核、图片打标与智能裁剪、PDF 文本提取等功能，并支持 WP-CLI 批量分类和通过过滤器在数据库外管理 AI 凭据。需要 PHP 7.4+ 与 WordPress 7.0+，各功能可能另有服务要求，使用本身免费但调用的云服务可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言处理：摘要、标题、扩写/缩写、全文起草、音频转录、文本转语音、评论审核
- 图像处理：生成图像、alt 文本、图片打标、智能裁剪、PDF 文本提取
- 支持本地运行 Ollama LLM 与 Stable Diffusion
- 内置过滤器可在数据库外管理 AI 凭据，WP-CLI 支持批量分类

## 适用场景

- 为 WordPress 文章自动生成摘要、标题和配图
- 给站点图片批量补齐 alt 文本与标签
- 将评论自动审核敏感内容
- 本地运行 LLM 处理站点内容以保证数据隐私

## 场景标签

`图像生成` `图像视频处理` `AI 写作` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L15: Tap into leading cloud-based services like OpenAI, Microsoft Azure AI, Google Gemini and IBM Watson to augment your
> L86: ## Run locally hosted LLMs

## 星数曲线

```mermaid
xychart-beta
    title "10up/classifai 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 712 --> 717
    line [714, 713, 714, 715, 716, 716]
```

2026-12-04 714 → 2027-01-02 716（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `5ad14db504b9` · [字段定义](../../DATASET.md)*
