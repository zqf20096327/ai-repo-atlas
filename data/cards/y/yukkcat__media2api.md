# yukkcat/media2api

⭐ 21 · Go · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/yukkcat/media2api) · [官网](https://api.klong.lat) · 个人维护 · 中文 README

**自托管多厂商生图模型的跨协议 API 网关与控制台**

以 Go 编写、React 控制台的图片生成/编辑 API 网关：接入单一上游渠道后映射为统一公开模型名，供 OpenAI SDK、New API、Gemini 客户端及异步批处理系统调用。支持 19+ 图片协议双向转换、SSE 流式与统一异步任务接口、按优先级/权重路由与跨渠道故障转移、本地与 S3/R2/OSS 存储。部署依赖 Docker、PostgreSQL 与 Redis，当前处于 RC 测试阶段，数据库结构可能发生不兼容变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI Images、Gemini、FLUX、Seedream 等 19+ 协议双向互通
- 按优先级分层调度、同优先级权重负载均衡，异常状态码跨渠道自动重试与冷却
- 统一异步任务提交/轮询/取图/取消接口，支持 SSE 流式与 partial_images 预览帧
- 密钥级协议范围与模型白名单管控，全链路请求报文与 Token 消耗审计

## 适用场景

- 自托管统一管理多厂商生图渠道并对外提供 OpenAI/Gemini 兼容接口
- 将单一上游生图模型映射为公开模型名供多协议客户端调用
- 为生图服务配置渠道容灾、并发控制与调用日志审计

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向多厂商 AI 生图与改图模型的跨协议 API 网关（2API）与自托管管理控制台 接一次上游渠道，双向打通 OpenAI Images、Google Gemini、FLUX、Seedream、即梦、Grok 等 19+ 图片协
> L27: Media2API 专注于图片生成与图片编辑协议的统一编排、格式互转、故障转移与资产托管。即使你手头只有单一上游渠道（例如 Gemini、Seedream 或 FLUX），也能将其映射为统一的公开模型名，同时供 OpenAI SD

## 星数曲线

```mermaid
xychart-beta
    title "yukkcat/media2api 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-15", "2026-12-30", "2027-01-02"]
    y-axis "stars" 17 --> 22
    line [18, 20, 21, 21]
```

2026-12-09 18 → 2027-01-02 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c110f750184a` · [字段定义](../../DATASET.md)*
