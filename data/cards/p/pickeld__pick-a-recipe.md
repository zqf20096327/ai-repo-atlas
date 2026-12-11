# pickeld/pick-a-recipe

⭐ 61 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/pickeld/pick-a-recipe) · 个人维护

**自托管服务：把烹饪视频转成结构化食谱**

自托管 Web 服务：粘贴 TikTok/YouTube/Instagram 等视频链接后，用 yt-dlp 下载、本机 Whisper 转写、视觉模型读取屏幕文字，经 LLM 生成含用量、步骤、菜品照片与营养的结构化食谱；也支持网页、照片、PDF 输入。附带食谱库、膳食计划、购物清单、烹饪模式与 Sous Chef 功能，可导出至 Mealie/Tandoor。运行需 Docker 与至少一个 LLM API key（或本地模型），单容器支持 amd64/arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频→转写→屏幕识别→LLM 结构化的食谱提取流水线
- Whisper 在本地运行，音频不出服务器
- 支持 OpenAI/Anthropic/Gemini 及任何 OpenAI 兼容端点
- 内置食谱库、膳食计划、购物清单与导出

## 适用场景

- 把刷到的烹饪视频存成可搜索的结构化食谱
- 按现有食材让 Sous Chef 找菜谱并规划一周
- 将食谱导入已有的 Tandoor/Mealie 实例
- 树莓派上自托管家庭厨房管理

## 场景标签

`语音识别` `文档解析` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: **Turn any cooking video or recipe page into a clean, structured recipe, on a server you own.**
> L47: - 🧠 **Bring your own model**: OpenAI, Anthropic, Google Gemini, or any OpenAI-compatible endpoint (OpenRouter, Groq
> L28: - 🎙️ **Speech to text** with Whisper running on your server (no audio leaves it), or any provider with an OpenAI-co

## 星数曲线

```mermaid
xychart-beta
    title "pickeld/pick-a-recipe 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-09", "2026-12-11"]
    y-axis "stars" 54 --> 62
    line [55, 56, 57, 58, 59, 60, 61, 61]
```

2026-11-12 55 → 2026-12-11 61（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `26ce2722c934` · [字段定义](../../DATASET.md)*
