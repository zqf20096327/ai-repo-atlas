# virtuehearts/ceti-node

⭐ 26 · Python · 推送 2026-12-17 · [GitHub](https://github.com/virtuehearts/ceti-node) · [官网](ceti.darknet.ca) · 个人维护

**本地 P2P 节点：检索本地知识库生成免token回答**

一个 Python 实现的本地 AI 节点：按'零 token 服务'设计目标，回答时同时查询 AIML 磁带、事实库、向量记忆、本地库与签名数据集，由本地模型组合生成答案；后台代理在空闲时段研究并提炼知识写入本地。节点间通过签名与 Tor onion 路由做 P2P 分发，每次写入记录哈希链签名账本。内置工具代理 Mya（终端/文件/编辑器/路由架），模型从 Hugging Face 下载 GGUF 放入 models/。Windows 测试为主，跨平台 zip 发行，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 服务时纯检索、零 token 的分层回答机制（facts/AIML/向量记忆/本地库）
- 内置 EmbeddingGemma 向量记忆，每条回复附来源追溯与签名账本
- 节点 P2P 网络：签名互信、Tor onion 发现、无中心服务器
- 可配置路由架：最多 3 个 provider 槽位，支持任意 OpenAI 兼容端点

## 适用场景

- 在自己硬件上运行不依赖云端的问答与知识沉淀
- 与可信节点交换签名知识组成去中心化网络
- 用本地工具代理执行文件、shell、浏览等任务

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: CETI is a local brain that answers from what it knows, instead of a model guessing in the moment. The model is the 
> L86: - **Every tier answers at once.** Facts, AIML cassettes, vector memory, your library, signed datasets — the ladder 

## 星数曲线

```mermaid
xychart-beta
    title "virtuehearts/ceti-node 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-12-02", "2026-12-05", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 27
    line [10, 14, 15, 19, 22, 25, 26, 26]
```

2026-11-20 10 → 2026-12-19 26（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bdffa6b50b68` · [字段定义](../../DATASET.md)*
