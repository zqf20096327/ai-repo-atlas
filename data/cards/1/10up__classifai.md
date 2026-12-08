# 10up/classifai

⭐ 714 · PHP · GPL-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/10up/classifai) · [官网](https://classifaiplugin.com) · 组织维护

**为 WordPress 站点接入云端 AI 的内容处理插件**

10up 维护的 WordPress 插件，将 OpenAI、Microsoft Azure AI、Google Gemini、IBM Watson 等云端服务接入 WordPress 内容工作流。功能覆盖语言处理（摘要、标题、正文扩缩、文章起草、音频转录、评论审核、文本转语音、内容分类、相关内容推荐）与图像处理（生成图像、alt 文本、图像标签、智能裁剪、PDF 文本提取），支持 WP-CLI 批量分类。使用前需注册免费 ClassifAI key，各功能需分别配置对应服务；安装细节在官方文档站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言处理与图像处理两类功能，含转录、TTS、内容分类与图像标签
- 部分功能可配置本地托管 LLM（Ollama/Stable Diffusion）
- 内置过滤器可在数据库外管理 AI 凭据（如环境变量）
- WP-CLI 批量分类内容

## 适用场景

- 为 WordPress 文章自动生成摘要、标题与 alt 文本
- 给站点加朗读（text-to-speech）与音频转录功能
- 批量给存量内容打分类标签
- 用本地 LLM 保证内容处理的数据隐私

## 场景标签

`图像生成` `语音合成` `图像视频处理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: > Supercharge WordPress Content Workflows and Engagement with Artificial Intelligence.
> L15: Tap into leading cloud-based services like OpenAI, Microsoft Azure AI, Google Gemini and IBM Watson to augment your
> L60: ## Requirements

## 星数曲线

```mermaid
xychart-beta
    title "10up/classifai 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 712 --> 715
    line [714, 713, 714, 714]
```

2026-11-08 714 → 2026-12-08 714（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `130a9d15d73e` · [字段定义](../../DATASET.md)*
