# Shishir435/ollama-client

⭐ 75 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Shishir435/ollama-client) · [官网](https://www.ollamaclient.in) · 个人维护

**浏览器侧边栏扩展，连接本地 LLM 服务聊天**

以 Chrome/Firefox 侧边栏形式运行的浏览器扩展：连接本地模型服务器（Ollama、LM Studio、llama.cpp），支持流式对话、分支、标签、导出备份；内置本地 RAG（关键词+向量混合检索，离线嵌入随扩展捆绑）、标签页上下文附加、选中文本发送聊天，另有实验性浏览器 agent（仅 Chromium）。附带 olc CLI 自动配置 Ollama 跨域访问并可经 Docker 启动 SearXNG 私有搜索。聊天记录、文件与嵌入均存储本地。面向在本地运行 LLM 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Ollama、LM Studio、llama.cpp 三种本地 provider，支持任意 OpenAI 兼容服务器
- 本地 RAG：混合关键词+向量检索，离线嵌入随扩展捆绑
- olc CLI 自动配置 Ollama 跨域访问，并可用 Docker 启动 SearXNG 私有搜索
- 浏览器 agent（实验性）可打开网页、点击、填表，操作前需确认

## 适用场景

- 在浏览器侧边栏与本地运行的模型对话
- 对本地文件做检索问答（RAG）
- 把网页选中文本或标签页内容直接发给模型
- 通过本地 SearXNG 实现不外泄查询的联网搜索

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: A browser side panel for chatting with local and self-hosted LLMs. Your chats, files and embeddings stay on your mac
> L24: - **Providers:** Ollama, LM Studio and llama.cpp built in; vLLM, LocalAI, KoboldCPP or any OpenAI-compatible server
> L51: |Ollama|`http://localhost:11434`|

## 星数曲线

```mermaid
xychart-beta
    title "Shishir435/ollama-client 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-09"]
    y-axis "stars" 71 --> 77
    line [72, 73, 74, 75, 76, 75, 75]
```

2026-11-10 72 → 2026-12-09 75（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2d080bbb06b2` · [字段定义](../../DATASET.md)*
