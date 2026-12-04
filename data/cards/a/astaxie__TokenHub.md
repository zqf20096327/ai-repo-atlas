# astaxie/TokenHub

⭐ 1,466 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/astaxie/TokenHub) · [官网](https://thinkinai-labs.github.io/tokenhome/) · 个人维护 · 中文 README

**给企业提供统一 AI 模型接入与用量治理的私有网关**

Go 编写、以 Docker Compose 或 systemd 原生方式部署的企业 Token 治理网关，在每次模型调用前施加路由、权限、配额与预算控制：按场景/成本/健康度/fallback 策略选模型，按项目与团队分发 API key 而非复制上游密钥，用量日志归属到用户/项目/模型，并与上游账单做对账。提供用户/团队负责人/管理员三类工作台，默认 SQLite 单机部署，PostgreSQL 支持多实例，控制台支持英中日俄四种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API（chat/completions、embeddings、images）与 Anthropic Messages API
- 原生 Provider 适配器覆盖 OpenAI/Azure/Anthropic/Gemini/DeepSeek/Qwen 等，含 150+ 模板
- 用量分析与请求日志按用户/项目/团队/模型/成本中心归属
- SQLite-first 私有部署，支持 systemd 与 Docker Compose，PostgreSQL 多实例

## 适用场景

- 企业内部为各团队统一分发受控的模型访问 key 与配额
- 财务与平台团队核对内部用量与上游账单，解释 AI 成本
- 管理员通过路由策略切换模型而无需改写客户端代码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  TokenHub is enterprise Token Governance infrastructure for AI: model routing, access control, token cost optimizati
> L26: TokenHub gives enterprises a governance layer for the AI model lifecycle, from provider access and project keys to 

## 星数曲线

```mermaid
xychart-beta
    title "astaxie/TokenHub 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1385 --> 1473
    line [1409, 1410, 1392, 1428, 1431, 1434, 1439, 1441, 1442, 1444, 1447, 1448, 1450, 1449, 1450, 1449, 1451, 1453, 1454, 1459, 1462, 1464, 1466, 1466]
```

2026-11-01 1,409 → 2026-12-04 1,466（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `7ef3216951af` · [字段定义](../../DATASET.md)*
