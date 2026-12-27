# NHTanvir/tiny-ai-gateway

⭐ 3 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/NHTanvir/tiny-ai-gateway) · 个人维护

**自托管 LLM 网关：按 key 限流、故障回退与用量日志**

单进程 TypeScript 服务器，将 OpenAI 与 Anthropic 上游置于网关之后：在客户端密钥、模型别名、上游三个层级施加 RPM/TPM/并发限制，超限返回 429 与 Retry-After；按别名配置有序或加权回退目标，仅在首字节前切换，失败上游进入冷却期。配置写入 gateway.json，密钥仅存 SHA-256 哈希并支持 $ENV 引用；流式响应按字节透传，用量日志为 JSONL 日文件且不含提示词与响应文本。限制：限流仅限单进程，无 Web 控制台、账户、计费及图像/音频/实时端点，未对真实上游端点测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端密钥/模型别名/上游三级 RPM、TPM 与并发限制
- SSE 流按字节透传，回退仅在首字节前切换并带冷却机制
- gateway.json 配置即代码：SHA-256 存储密钥、$ENV 替换、--watch 热重载
- JSONL 用量日志不含提示词与响应文本

## 适用场景

- 自托管代理团队访问 OpenAI/Anthropic API 并按人限流
- 多个上游间配置故障回退避免单点不可用
- 按密钥统计近 7 天的模型调用用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # tiny-ai-gateway: a self-hosted AI gateway with per-key limits, fallback and usage logs in one small process
> L16: - **No protocol conversion:** OpenAI-shape routes (`/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`) go to
> L23: - Limits are per process (no Redis, no multi-node sharing); there is no web console, user accounts, billing, or ima

## 星数曲线

```mermaid
xychart-beta
    title "NHTanvir/tiny-ai-gateway 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `435e3f4cfa14` · [字段定义](../../DATASET.md)*
