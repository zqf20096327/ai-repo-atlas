# hugalafutro/model-hotel

⭐ 58 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hugalafutro/model-hotel) · 个人维护

**多供应商 LLM 网关：统一端点、自动故障转移与模型发现**

用 Go/TypeScript/React 构建的 AI 网关，在用户的多个 LLM 供应商（云端或自托管）前提供单一 OpenAI 兼容端点。同一模型名来自多个供应商时自动组成故障转移组，按优先级依次路由，配额耗尽或宕机的供应商被跳过并在恢复后自动重新加入。支持按计划自动发现模型、hotel/ 前缀的全局路由、每模型熔断器、按客户端的虚拟密钥（SHA-256 哈希存储、速率/预算限制）。设计上不记录用户提示词内容，仅记录路由与计量所需元数据。提供 Docker 部署与在线演示实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 OpenAI 兼容端点 + 透明故障转移（指数退避、TTFT 探针、流式停顿看门狗）
- 添加供应商即自动发现模型，可按计划同步并填充定价/上下文长度等元数据
- hotel/ 模型名前缀路由到全部健康供应商，带每模型熔断与配额自动恢复
- 虚拟密钥体系：SHA-256 哈希存储、每键速率限制与日/周/月预算

## 适用场景

- 把多个云端和自托管 LLM 供应商聚合到一个端点后面统一调用
- 关键业务请求需要供应商宕机或配额耗尽时自动切换
- 给团队不同成员/服务分发带预算和限流的独立 API 密钥
- 分析请求延迟来自供应商还是代理本身的开销分解

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Multi-Provider AI Gateway
> L27: A single OpenAI-compatible endpoint in front of all your LLM providers, cloud or self-hosted. Add the same model fr
> L48: All of them are called through the same `/v1/chat/completions` endpoint; the proxy handles model ID mapping and fai

## 星数曲线

```mermaid
xychart-beta
    title "hugalafutro/model-hotel 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-11-27 58 → 2026-12-26 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4ab495ebf689` · [字段定义](../../DATASET.md)*
