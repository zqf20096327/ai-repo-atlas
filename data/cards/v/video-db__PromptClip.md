# video-db/PromptClip

⭐ 182 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/video-db/PromptClip) · [官网](https://docs.videodb.io/build-with-videodb-35) · 组织维护

**让开发者用自然语言提示从视频中生成剪辑片段**

基于 VideoDB 的视频剪辑工具：上传本地/YouTube/S3 等来源的视频后，用自然语言提示定位片段（如“找出搞笑瞬间”），由所选 LLM 完成检索与排序，生成可播放的剪辑链接，并可调整时长、排名、添加音乐或图片叠加。提供三个实验用 notebook（文本/视觉/多模态）。现可将 VideoDB 接入 Claude、ChatGPT 或任意 MCP 客户端直接使用；需 VideoDB API key 与 LLM API key，免费额度带积分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言提示定位视频片段并生成剪辑链接
- 支持接入 Claude、ChatGPT 及远程 MCP 服务器使用
- 支持 OpenAI、Claude、Gemini 等 LLM 作为后端
- 提供文本/视觉/多模态三个 notebook 实验剪辑与结果排序

## 适用场景

- 从长视频中提取搞笑瞬间或节目亮点做成短片
- 为社交媒体生成视频预告片段
- 从播客/讲座中抽取特定话题的片段
- 定位产品评测或赞助商提及的段落

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L14:  Create video clips using LLM prompts
> L22: Now you can ask for the same clips in Claude and ChatGPT. The videos you upload with PromptClip are stored in your 
> L44: * 🔍 Prompt that video in natural language with queries like `Show funny moments in the video`
> L71: - **Install dependencies:** Run `pip install -r requirements.txt` in your terminal.

## 星数曲线

```mermaid
xychart-beta
    title "video-db/PromptClip 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-11"]
    y-axis "stars" 181 --> 183
    line [182, 182]
```

2026-12-05 182 → 2026-12-11 182（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a573419d2a07` · [字段定义](../../DATASET.md)*
