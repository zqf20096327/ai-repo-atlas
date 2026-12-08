# Practice019/multi2api

⭐ 37 · Go · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Practice019/multi2api) · 个人维护 · 中文 README

**把 15 个 AI 上游聚合为 OpenAI 兼容 API 的多账号网关**

Go 编写的反向代理网关，将多个上游账号聚合成一个 OpenAI 兼容的 base_url + api_key，客户端按 OpenAI 协议调用，网关负责上游选号、签到、续期、冷却与排障。机制包括统一账号池状态机（健康/冷却/熔断）、会话粘性、定时签到保活、生图端点与对话工具注入、/ui 管理控制台。上游以目录+接口实现方式接入，新增上游核心包零改动，并有架构可执行断言守护。提供 Windows/Linux/macOS 预编译二进制与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点：/v1/chat/completions（流式/非流式）、/v1/images/generations、/v1/models
- 统一账号池：健康/冷却/熔断/禁用状态机，按权重选号，坏号自动摘除
- 网关侧执行注入工具（生图/联网搜索），agent 框架零配置可用
- 已接入 15 个上游，含 Anthropic 协议族的协议转换层

## 适用场景

- 把多个上游账号聚合成一个 OpenAI 协议入口供应用调用
- 自动完成多账号的签到、续期与额度管理
- 在服务器上自托管一个带管理控制台的 LLM 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **multi2api 是一个多上游聚合反代网关**：把多个上游账号聚合成一个 OpenAI 兼容的
> L35: |🔌 **OpenAI 兼容**|`POST /v1/chat/completions`（流式/非流式）、`POST /v1/images/generations`（**生图**）、`GET /v1/models`、`GET /h

## 星数曲线

```mermaid
xychart-beta
    title "Practice019/multi2api 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-08"]
    y-axis "stars" 31 --> 38
    line [32, 33, 34, 35, 36, 37, 37]
```

2026-11-08 32 → 2026-12-08 37（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b543458f557d` · [字段定义](../../DATASET.md)*
