# dcnetio/web-dc-api

⭐ 469 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/dcnetio/web-dc-api) · 组织维护 · 中文 README

**面向浏览器开发者的去中心化 Web 应用 SDK，无需服务器**

web-dc-api 是运行在现代浏览器中的 TypeScript SDK，将钱包登录、用户私有数据库（ThreadDB）、共享 KeyValue、加密文件、评论、消息箱、实时消息、音视频、白板、支付等能力封装进单一 DC 实例。AI 相关能力仅为其中一个模块（dc.aiproxy），提供流式模型调用、MCP 与实时语音接入。错误处理采用元组或异常两种约定；包提供 ESM/CommonJS/类型声明，SSR 框架需从客户端加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 DC 实例集成身份、数据库、文件、消息、RTC、支付等模块
- 三种数据能力：用户私有 ThreadDB、按写作者隔离的 KeyValue、全局共享 KeyValue
- dc.aiproxy 模块支持流式模型调用、MCP、异步资源与实时语音
- 支持钱包登录、微信/短信登录与自动登录恢复机制

## 适用场景

- 在浏览器中开发无需自建服务器的 DApp
- 为应用接入钱包身份与用户私有数据存储
- 在应用中调用 AI 模型与 MCP 能力
- 实现评论时间线、私信、音视频通话等社交功能

## 场景标签

 · 领域:去中心化 Web 开发/SDK

## 证据(README 行号)

> L3: `web-dc-api` 是面向浏览器的去中心化应用 SDK。它把钱包身份、用户私有数据库、共享 KeyValue、文件、评论、消息、AI 代理、实时通信、白板和支付能力统一在一个 `DC` 实例中。
> L21: |AI 与 MCP|`dc.aiproxy`|流式模型调用、MCP、异步资源、实时语音|`DoAIProxyCall`、`GenerateAndPollAIResource`|服务配置和用户授权|
> L40: - SDK 的主要运行目标是现代浏览器，而不是纯 Node.js 服务端。

## 星数曲线

```mermaid
xychart-beta
    title "dcnetio/web-dc-api 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 435 --> 852
    line [818, 749, 510, 509, 469, 469]
```

2026-11-24 818 → 2026-12-23 469（-349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `830254021648` · [字段定义](../../DATASET.md)*
