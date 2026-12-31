# video-db/StreamRAG

⭐ 507 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/video-db/StreamRAG) · 组织维护

**开发者在 ChatGPT/Claude 中搜索并播放自己视频集合的 Agent**

基于 VideoDB 的视频检索与流式播放 Agent：开发者上传视频链接构建集合，通过 ChatGPT、Claude 或远程 MCP 服务器在对话中搜索视频内容、获取 RAG 摘要回答并播放对应片段，还可将集合发布到 ChatGPT Store。技术栈为 Python/Flask，配置 VideoDB API key 后本地运行；仓库现为构建自有版本的参考实现，完整指南移至 video-db/skills。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 ChatGPT/Claude 中搜索视频集合并播放对应片段
- 提供远程 MCP 服务器地址供 Cursor 等 MCP 客户端接入
- RAG 摘要回答与单视频要点提取
- 支持将可搜索集合发布到 ChatGPT Store

## 适用场景

- 在对话中检索自己的视频库并直接播放关键时刻
- 把视频问答以 GPT 形式发布到 ChatGPT Store
- 为特定视频生成要点总结

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L24: Now you can search your video collection in ChatGPT and Claude without building a custom GPT. The collection you up
> L46: * 📚 Upload multiple videos to create a library or collection.
> L49: * 📝 Receive summarized text answers (RAG).

## 星数曲线

```mermaid
xychart-beta
    title "video-db/StreamRAG 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31"]
    y-axis "stars" 505 --> 508
    line [506, 507, 507]
```

2026-12-02 506 → 2026-12-31 507（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `39b971c36f02` · [字段定义](../../DATASET.md)*
