# 10up/classifai

⭐ 714 · PHP · GPL-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/10up/classifai) · [官网](https://classifaiplugin.com) · 组织维护

**为 WordPress 网站接入多家 AI 服务的内容增强插件**

以 WordPress 插件形式接入 OpenAI、Microsoft Azure AI、Google Gemini、IBM Watson、xAI、Together AI、ElevenLabs、Amazon Polly 等云服务及本地 Ollama/Stable Diffusion，为站点提供摘要摘录、标题生成、文本扩缩、全文起草、图像生成、音频转录、文本转语音、评论审核、内容分类、图像标注/智能裁剪/PDF 文本提取、推荐内容等功能，并支持 WP-CLI 批量分类与 robots.txt 屏蔽 AI 爬虫。要求 PHP 7.4+ 与 WordPress 7.0+，使用前需注册免费的 ClassifAI key，具体安装与配置见其文档站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整合十余家云 AI 服务与本地 Ollama/Stable Diffusion 作为可选后端
- 语言处理（摘要/标题/转录/转语音/分类）与图像处理（alt text/裁剪/标注/生成）两类功能
- WP-CLI 批量分类与凭据过滤器（可用环境变量管理密钥）
- 支持配置本地托管 LLM 以实现数据私有与零调用成本

## 适用场景

- 给 WordPress 文章自动生成摘要、标题和图片 alt text
- 为站内内容做自动分类与相关内容推荐
- 把文本转成朗读音频供前台播放
- 批量审核评论中的敏感内容

## 场景标签

`AI 写作` `图像生成` `图像视频处理` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: > Supercharge WordPress Content Workflows and Engagement with Artificial Intelligence.
> L15: Tap into leading cloud-based services like OpenAI, Microsoft Azure AI, Google Gemini and IBM Watson to augment your
> L19: * Generate a summary of post content and store it as an excerpt using OpenAI's ChatGPT API, Microsoft Azure's OpenA

## 星数曲线

```mermaid
xychart-beta
    title "10up/classifai 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-05", "2026-12-06", "2026-12-11"]
    y-axis "stars" 712 --> 715
    line [714, 713, 714, 714]
```

2026-11-12 714 → 2026-12-11 714（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `4b96b0156864` · [字段定义](../../DATASET.md)*
