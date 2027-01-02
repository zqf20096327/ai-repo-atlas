# uniteonline/1c-llm-api-integration

⭐ 4 · 1C Enterprise · MIT · 推送 2026-12-26 · [GitHub](https://github.com/uniteonline/1c-llm-api-integration) · [官网](https://modelseed.dev/docs/neyroset-dlya-1c-programmirovanie-api/) · 组织维护

**1С 企业开发者接入任意 OpenAI 兼容 LLM API 的 BSL 模块**

面向 1С:Предприятие 8.3 程序员的服务器端 BSL 模块：通过内置 HTTPСоединение/HTTPЗапрос 与 JSON 对象发送请求到 /v1/chat/completions 并解析回复，处理 1С 默认输出 BOM 导致 LLM API 返回 400 的问题，无需外部组件、扩展或 COM 对象。可对接本地 Ollama/vLLM、DeepSeek API、Modelseed 节点及任何 OpenAI 兼容网关，另提供基于 GET /v1/models 的网关/TLS/密钥诊断函数，并给出 152-ФЗ 个人数据脱敏代理方案与四个典型业务场景示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯内置 BSL 实现，无外部组件/扩展/COM 依赖
- 处理 1С JSON 的 UTF-8 BOM 问题避免 HTTP 400
- 支持本地 Ollama/vLLM 完全离线运行
- 提供 /v1/models 网关、TLS 与密钥连通性诊断

## 适用场景

- 1С 系统中分类客户来函并按负责人路由
- 生成商品描述用于 Ozon/Wildberries 上架
- 俄罗斯企业按 152-ФЗ 要求通过本地推理或脱敏代理接入 LLM

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Готовый серверный модуль на встроенном языке **1С (BSL)** через штатные объекты `HTTPСоединение` / `HTTPЗапрос` / `З
> L9: Работает с **любым** OpenAI-совместимым API:
> L21:  - `ОтправитьЗапросLLM(ТекстЗапроса, APIКлюч, Модель, СистемныйПромпт, МаксТокенов, Хост, Порт, ИспользоватьTLS, Та

## 星数曲线

```mermaid
xychart-beta
    title "uniteonline/1c-llm-api-integration 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0fe19636cc4b` · [字段定义](../../DATASET.md)*
