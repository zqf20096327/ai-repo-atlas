# Sukina-Lab/Paper2Gal

⭐ 10 · HTML · Apache-2.0 · 推送 2026-07-30 · [GitHub](https://github.com/Sukina-Lab/Paper2Gal) · 组织维护 · 中文 README

**把学术论文转成 AI 角色对话式 Galgame 的本地讲解工具**

开源复刻版 Paper2Gal：上传 PDF/DOCX/TXT 论文，由 LLM 生成 Galgame 风格对话剧本，在浏览器中通过分支选项、课堂提问、结合 PDF 图表的精读模式、黑板公式展示与 TTS 语音进行互动学习。前后端分离（FastAPI + SPA + SQLite），数据本地存储。需 Python 3.10+ 与现代浏览器；首次使用须在设置页配置 OpenAI 兼容 API（Base URL、Key、模型），原版为闭源固定 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 生成含分支选项与问答互动的 Galgame 讲解剧本
- 支持任意 OpenAI 兼容 API（如 DeepSeek、智谱、本地 Ollama）
- 课堂提问与基于 PDF 图表的精读模式
- Edge TTS / OpenAI TTS 多后端语音播报

## 适用场景

- 想在本地把论文转成互动式视觉小说来学习
- 自定义 LLM 模型生成讲解剧本
- 通过课堂提问与精读模式深入理解论文

## 场景标签

`文档问答` `科研工具` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: **让论文变成一场浪漫的冒险** — 将学术论文转化为互动式视觉小说（Galgame），通过可爱的 AI 角色以对话形式讲解论文内容。
> L18: - **剧本生成**：利用 LLM 将论文内容转化为 Galgame 风格的对话剧本
> L61: > 支持所有 OpenAI 兼容的 API 服务（如 DeepSeek、智谱、本地 Ollama 等）

## 星数曲线

```mermaid
xychart-beta
    title "Sukina-Lab/Paper2Gal 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-27 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e88127e47b04` · [字段定义](../../DATASET.md)*
