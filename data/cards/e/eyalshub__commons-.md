# eyalshub/commons-

⭐ 4 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/eyalshub/commons-) · 个人维护

**本地 LLM 网关：记录调用、记忆注入、路由模型并统计成本**

运行在用户机器上的本地 LLM 网关，位于聊天客户端/Agent 与模型提供商之间。它把记忆注入最新用户消息而不改写 system 前缀，以保留提供商的 prompt 缓存；用 SQLite 与 JSONL 记录每次请求的 token、成本、延迟与错误，按请求计价并支持每日警告与硬上限；commons-auto 从首条消息选模型并在 429/5xx 时降级。需 Node.js ≥ 22.18，密钥存本地 .env，仅监听回环地址，单用户设计。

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

- 记忆写入最新用户消息，保持缓存前缀字节一致（带 replay 测试）
- SQLite+JSONL 全量记录 token、成本、延迟、工具调用，密钥先脱敏
- commons-auto 路由：分类器选模型、允许一次升级、429/5xx 降级
- judge 模型判冲突：旧记忆标记 superseded，可 restore 撤销

## 适用场景

- 让 Claude Code 等客户端使用任意 OpenAI 兼容模型
- 统计和限制自己在多个客户端上的 LLM 支出
- 给聊天应用加跨会话记忆而不破坏 prompt 缓存
- 在多家提供商之间做故障降级路由

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L18: Commons runs on your machine, between your chat UIs and agents and the model providers you pay. Every request passe
> L71: |**Routing**|`commons-auto` picks a model from the first message (a small classifier, or the optional Jev router), 
> L163: - No Docker image for Commons itself yet (Docker is only for the optional helpers); install is Node and `npm insta


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `18187a93c949` · [字段定义](../../DATASET.md)*
