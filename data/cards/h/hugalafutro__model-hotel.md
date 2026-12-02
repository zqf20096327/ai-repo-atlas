# hugalafutro/model-hotel

⭐ 58 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/hugalafutro/model-hotel) · 个人维护

**多提供商 LLM 网关：统一端点、故障转移、模型自动发现**

以单个 OpenAI 兼容端点代理多个云上或自托管 LLM 提供商：同一模型名出现在多个提供商时自动组成故障转移组，请求按优先级顺序转发，配额耗尽或故障的提供商被跳过并在重置后自动回归。机制包括 hotel/ 前缀路由、按模型熔断器、指数退避重试、TTFT 探测与流中止看门狗、SHA-256 哈希的虚拟密钥（限速/预算/提供商限制）、请求延迟与成本分解日志。默认不存储用户提示内容；提供 Web 仪表盘与 Android 伴侣应用，Docker 镜像部署，并给出在线演示实例。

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

- 单 OpenAI 兼容端点代理全部提供商，客户端无感知故障转移
- hotel/ 前缀路由与按模型熔断器，配额耗尽的提供商自动停用与回归
- 模型自动发现与定时同步，元数据按 live API→内置目录→models.dev 优先级填充
- 虚拟密钥：按密钥限速、预算、提供商限制，密钥哈希存储；提示内容默认不记录

## 适用场景

- 为多个 LLM 提供商配置统一接入端点与自动故障转移
- 为不同用户或服务分发带配额与预算限制的 API 密钥
- 自托管与云上模型混合部署并集中监控请求延迟与花费
- 不希望代理记录用户提示内容的私有部署场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Multi-Provider AI Gateway
> L27: A single OpenAI-compatible endpoint in front of all your LLM providers, cloud or self-hosted. Add the same model fr
> L48: All of them are called through the same `/v1/chat/completions` endpoint; the proxy handles model ID mapping and fai

## 星数曲线

```mermaid
xychart-beta
    title "hugalafutro/model-hotel 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-12-02"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-10-30 57 → 2026-12-02 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `50ce18fa5816` · [字段定义](../../DATASET.md)*
