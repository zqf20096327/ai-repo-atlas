# video-db/PromptClip

⭐ 183 · Jupyter Notebook · MIT · 推送 2026-12-23 · [GitHub](https://github.com/video-db/PromptClip) · [官网](https://docs.videodb.io/build-with-videodb-35) · 组织维护

**让开发者用自然语言提示从视频中生成剪辑片段**

PromptClip 是一个 Python 参考实现：上传本地文件、YouTube、S3 等来源的视频后，用自然语言提示（如“找出有趣瞬间”）检索片段并生成可播放的剪辑，支持对结果排序、调整时长、制作 supercut 及添加音乐/图片叠加。README 另提供 Claude、ChatGPT 一键接入与远程 MCP 服务器（mcp.videodb.io/mcp）路径，上传的视频存于用户的 VideoDB 账户，生成剪辑以链接形式返回。运行需 VideoDB API key 与 LLM API key，通过运行三个 Jupyter notebook 使用。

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
- 支持本地/YouTube/S3 等多种视频来源上传
- 文本、视觉与多模态三个 notebook 分别实验不同检索方式
- 提供远程 MCP 服务器与 Claude/ChatGPT 接入入口

## 适用场景

- 从长视频中快速剪出社交媒体预告片段
- 按语义查找视频中的特定时刻并截取
- 在 notebook 中实验提示与结果排序后微调剪辑

## 场景标签

`多模态` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14:  Create video clips using LLM prompts
> L44: * 🔍 Prompt that video in natural language with queries like `Show funny moments in the video`
> L47: * 🌟 Instantly watch the clip of those moments.

## 星数曲线

```mermaid
xychart-beta
    title "video-db/PromptClip 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-24", "2026-12-26"]
    y-axis "stars" 181 --> 184
    line [182, 183, 183]
```

2026-12-05 182 → 2026-12-26 183（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5c08d52c8c43` · [字段定义](../../DATASET.md)*
