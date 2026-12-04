# felladrin/MiniSearch

⭐ 613 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/felladrin/MiniSearch) · [官网](https://felladrin-minisearch.hf.space) · 个人维护

**浏览器内运行的私有 AI 搜索引擎，自托管单容器部署**

自托管搜索引擎加 AI 助手：AI 模型经 WebGPU 在浏览器标签页内运行（支持 GPU 或 CPU），无需 API key 与独立推理服务器。检索管线由内置 SearXNG 聚合文本与图片结果，服务端用小型 cross-encoder 模型本地重排，浏览器缓存结果并由模型生成带来源引用的回答，支持追问的对话记忆与推理展示。历史与统计存于浏览器本地。以单个 Docker 容器发布，也可部署到 Hugging Face Space。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 模型经 WebGPU 在浏览器内运行，模型下载一次由浏览器缓存
- SearXNG 聚合结果 + cross-encoder 本地重排的完整搜索管线
- 回答附来源引用，支持对话记忆、推理展示与朗读
- 可接入 OpenAI 兼容 API，服务端可代理 API key 不暴露给用户

## 适用场景

- 自托管一个不留查询记录到第三方的私人 AI 搜索入口
- 把自定义搜索引擎设为浏览器默认搜索或接入 Raycast
- 通过 OpenAI 兼容后端让实例使用自己的模型

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L17: MiniSearch is a self-hosted search engine with an AI assistant.
> L19: The AI can run entirely inside your browser tab, on GPU or CPU, so a working setup needs no API key, no separate in
> L24: - **AI in your browser.** Pick from several curated models that run on WebGPU where available and on CPU elsewhere.

## 星数曲线

```mermaid
xychart-beta
    title "felladrin/MiniSearch 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 601 --> 615
    line [606, 605, 602, 608, 609, 610, 611, 613, 614, 613, 613]
```

2026-11-01 606 → 2026-12-04 613（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b16aeca17576` · [字段定义](../../DATASET.md)*
