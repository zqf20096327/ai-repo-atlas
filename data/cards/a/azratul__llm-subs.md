# azratul/llm-subs

⭐ 10 · Python · GPL-3.0 · 推送 2026-10-14 · [GitHub](https://github.com/azratul/llm-subs) · 个人维护

**用 LLM 做上下文感知字幕翻译的 CLI 工具**

命令行字幕翻译工具：读取 pysubs2 支持的任意字幕格式或视频容器中的内嵌字幕轨，仅提取可见文本并带稳定 ID 送入 LLM，翻译后按原格式回插，保留 .ass 的定位、颜色、缩放、淡入淡出与样式。翻译时利用角色性别、敬语语域、人物关系、语气等上下文，可为剧集维护跨集术语与译名记忆。后端可选 agent CLI（claude/codex/antigravity/opencode）、本地 Ollama 或 LiteLLM；默认输出 .ass，可用 --format srt。需 Python≥3.11、uv 与 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只发送可见文本并按 ID 回插，保留 .ass 定位与样式
- 剧集级记忆：跨集保持译名、性别、敬语与术语一致
- 多后端：agent CLI、本地 Ollama、LiteLLM，本地后端文本不出机
- 支持从 .mkv 等容器 demux 内嵌字幕轨（需 ffmpeg）

## 适用场景

- 为电影或剧集生成目标语言外挂字幕
- 番剧翻译时保留 .ass 定位与样式
- 用本地模型翻译敏感内容，文本不离开本机
- 多集剧集保持人名与术语翻译一致

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: Contextual subtitle translator **from any language to any language** using an LLM through its
> L17: - **Design invariant:** the raw file is never sent to the LLM. It is parsed, only the *visible
> L168: llm-subs translate "/media/Movies/Movie.en.srt" \

## 星数曲线

```mermaid
xychart-beta
    title "azratul/llm-subs 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `779d38492f6f` · [字段定义](../../DATASET.md)*
