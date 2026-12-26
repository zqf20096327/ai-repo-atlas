# anojndr/grok.com-to-openai

⭐ 20 · Python · 推送 2026-12-16 · [GitHub](https://github.com/anojndr/grok.com-to-openai) · 个人维护

**把 grok.com 免费账号转为 OpenAI 兼容 API 的 FastAPI 代理**

基于 FastAPI 的代理服务，将登录 grok.com 的会话 cookie 转换为 OpenAI 兼容端点（Chat Completions、Responses API、模型列表、健康检查），支持流式输出、图片生成、文件/音频上传与多轮对话。通过 accounts.txt 管理多账号池：粘性会话绑定、轮询分配、配额冷却与热重载，SQLite 持久化会话记录，并能检测并隔离输出无关结果的降级账号。免费账号约每小时 7 次聊天查询，图片托管依赖 freeimage.host 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容的 /v1/chat/completions 与 /v1/responses 端点，支持流式与非流式
- 多账号池：会话粘性绑定、轮询、冷却与配置热重载
- 跨轮附件记忆：文件 id 按 SQLite 持久化并按内容哈希去重
- 检测降级网关（无关词云输出/错误图编辑）并故障转移与隔离

## 适用场景

- 用已有的 OpenAI 客户端接入 grok.com 免费账号的聊天与生图能力
- 多账号轮询分摊免费额度并自动跳过受限账号
- 为 llmcord-go 等机器人提供带来源引用的后端

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: Turn grok.com free accounts into an OpenAI-compatible API using FastAPI.
> L17: |`POST /v1/chat/completions`|Chat Completions API (stream + non-stream)|
> L150: server.py          FastAPI app, OpenAI-compatible endpoints

## 星数曲线

```mermaid
xychart-beta
    title "anojndr/grok.com-to-openai 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-27 17 → 2026-12-26 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7c1aa7fe34b7` · [字段定义](../../DATASET.md)*
