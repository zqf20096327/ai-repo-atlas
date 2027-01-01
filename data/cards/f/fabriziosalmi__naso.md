# fabriziosalmi/naso

⭐ 13 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/fabriziosalmi/naso) · [官网](https://fabriziosalmi.github.io/naso/) · 个人维护

**自托管数据泄露与暗网暴露监控平台，本地 LLM 辅助分诊**

面向组织自身暴露面监控的自托管平台：接入泄露语料、paste 站点、公开 GitHub、Telegram 频道与 onion 服务数据，经 RabbitMQ/Celery 异步流水线处理，将命中项聚类关联为身份并按广度、深度、时新性计算风险评分。LLM 组件以本地端点形式部署，结果按租户缓存于 Redis；另提供身份图谱、Tor 集群暗网侦察、防篡改审计账本与 SOAR webhook。提供 demo 视频与合成数据种子命令。作者强调仅限授权防御用途，部署方作为 GDPR 数据控制者承担合规责任。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入泄露语料、paste 站点、GitHub、Telegram 与 onion 服务并做身份聚类关联
- 本地 LLM 分诊，按会话历史+租户 ID 的 SHA-256 键缓存于 Redis
- RabbitMQ/Celery 双工作池：逐条处理并发 4，批量 dump 并发 1
- 硬编码容器基线（cap_drop ALL、只读根文件系统、EdDSA 会话与 JTI 黑名单）

## 适用场景

- 监控本组织凭据在泄露语料中的暴露情况
- 事件响应中关联多源泄露数据到具体身份
- 对 VIP/受保护身份做持续风险评分与升级监控

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L50: **🧠 Local AI with Response Caching**
> L80: |AI|Local LLM via SSE (Ollama / LM Studio compatible)|
> L13: identities, and triages it with a language model you run yourself. Every

## 星数曲线

```mermaid
xychart-beta
    title "fabriziosalmi/naso 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2027-01-01"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-02 11 → 2027-01-01 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5db4eb28f856` · [字段定义](../../DATASET.md)*
