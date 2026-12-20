# pickeld/pick-a-recipe

⭐ 65 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pickeld/pick-a-recipe) · 个人维护

**自托管服务：把烹饪视频链接转成结构化食谱**

自托管食谱提取与厨房管理服务：粘贴 TikTok/YouTube/Instagram 等视频链接后，经 yt-dlp 下载、服务端 Whisper 转写、视觉模型读取屏幕文字，用配置的 LLM 生成含用量、步骤、菜品照片与营养的结构化食谱。附带食谱库、膳食计划、购物清单、烹饪模式与 Sous Chef 功能；支持导出到 Mealie/Tandoor。运行需 Docker 与语言模型 API key（或本地模型），签名登录始终开启。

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

- yt-dlp 支持的任意视频站点链接提取食谱，音频不出本机
- 支持 OpenAI、Anthropic、Gemini 或任意 OpenAI 兼容端点（OpenRouter、Groq、Ollama、vLLM）
- 单容器发布，含 linux/amd64 与 linux/arm64 镜像（树莓派 4/5 可运行）
- 内置食谱库、膳食计划、购物清单与营养计算

## 适用场景

- 把收藏的烹饪视频整理成带用量的结构化食谱
- 在自建服务器上管理食谱库并规划一周饮食
- 把视频食谱批量导入 Tandoor/Mealie 食谱管理器

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Turn any cooking video or recipe page into a clean, structured recipe, on a server you own.**
> L7: Paste a TikTok, YouTube or Instagram link. Pick-a-Recipe watches it, listens to it,
> L47: - 🧠 **Bring your own model**: OpenAI, Anthropic, Google Gemini, or any OpenAI-compatible endpoint (OpenRouter, Groq

## 星数曲线

```mermaid
xychart-beta
    title "pickeld/pick-a-recipe 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 56 --> 66
    line [57, 58, 59, 60, 61, 64, 65, 65]
```

2026-11-21 57 → 2026-12-20 65（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `26b5b7becace` · [字段定义](../../DATASET.md)*
