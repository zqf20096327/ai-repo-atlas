# soummarin/hotel-chatbot

⭐ 5 · Python · 推送 2026-12-27 · [GitHub](https://github.com/soummarin/hotel-chatbot) · 个人维护

**多酒店隔离的多语言 RAG 礼宾聊天机器人平台**

基于 FastAPI、LangChain、ChromaDB 与 Ollama 的多租户酒店问答平台：每家酒店有独立 JSON 配置、品牌主题与专属向量集合，检索时强制 hotel_id 服务端过滤并做租户断言。支持 FR/EN/AR 三语含 RTL 界面与跨语言检索；PDF/Markdown 分块入索引、阈值检索与结构化事实注入提示词；会话持久化于 SQLite 并绑定酒店。限制包括非流式响应、纯稠密检索与单节点部署假设。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按酒店隔离的 ChromaDB 集合与服务端 hotel_id 过滤
- FR/EN/AR 三语支持含 RTL 与跨语言检索
- 提示注入、越界查询触发确定性本地化兜底回复
- Ollama 离线时降级为返回检索片段而非报错

## 适用场景

- 为多家酒店部署各自隔离的知识库客服机器人
- 在法语、英语、阿拉伯语客人之间提供三语问答
- 用本地 Ollama 与 8 GB 内存设备跑完整 RAG 流程

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L1: # Hotel Chatbot: Multilingual RAG Concierge for Several Hotels
> L3: **Hotel Chatbot** is a reusable, tenant-isolated **Multi-Hotel AI Concierge** platform built with **React**, **TypeS
> L55: |LLM Runtime|Ollama (`gemma3:1b` default, configurable URL & model)|

## 星数曲线

```mermaid
xychart-beta
    title "soummarin/hotel-chatbot 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-28 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `559222a3f86f` · [字段定义](../../DATASET.md)*
