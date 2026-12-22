# pickeld/pick-a-recipe

⭐ 65 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/pickeld/pick-a-recipe) · 个人维护

**自托管服务：从烹饪视频链接提取结构化菜谱并管理膳食**

自托管的菜谱提取与管理服务：粘贴 TikTok/YouTube/Instagram 等视频链接后，经 yt-dlp 下载、Whisper 语音转写、视觉模型读取屏幕文字，由 LLM 生成含配料用量、步骤、菜品照片与营养数据的结构化菜谱，也支持网页、照片、PDF 输入。附带菜谱库、膳食计划、购物清单、烹饪模式与 Sous Chef 助手。单容器运行，需配置语言模型 API key 或本地模型，支持导出到 Mealie/Tandoor。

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

- 视频→转写→视觉读取→LLM 生成结构化菜谱的完整流水线
- 支持 OpenAI、Anthropic、Gemini 及 OpenAI 兼容端点（含本地 Ollama/vLLM）
- 菜谱库、膳食计划、购物清单与 ICS 日历等厨房管理功能
- 提供 Docker 镜像（amd64/arm64）、CLI 与原生 Android 应用

## 适用场景

- 把收藏的烹饪视频转成可执行的菜谱存入自己的菜谱库
- 与 Tandoor/Mealie 配合导入和导出菜谱
- 根据现有食材让 AI 推荐菜谱并生成一周购物清单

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
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-22"]
    y-axis "stars" 56 --> 66
    line [57, 58, 59, 60, 61, 64, 65, 65]
```

2026-11-23 57 → 2026-12-22 65（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8a2774f4ea06` · [字段定义](../../DATASET.md)*
