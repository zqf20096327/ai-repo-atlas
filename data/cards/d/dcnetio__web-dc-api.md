# dcnetio/web-dc-api

⭐ 749 · JavaScript · 推送 2026-12-07 · [GitHub](https://github.com/dcnetio/web-dc-api) · 组织维护 · 中文 README

**面向浏览器的去中心化 Web 应用 SDK，整合身份/存储/AI 代理等能力**

web-dc-api 是一个浏览器端 TypeScript SDK，将钱包登录、用户私有数据库（ThreadDB）、共享 KeyValue、加密文件、评论、消息、AI 代理（dc.aiproxy）、实时音视频、白板和支付统一在一个 DC 实例中。运行目标为现代浏览器（需 ES2020、Web Crypto、IndexedDB、WebSocket），不支持服务端静态导入；钱包登录需真实用户交互触发，媒体与 Service Worker 需 HTTPS。提供 npm 包与 CDN 两种接入方式，含 React 接入示例。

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

- 统一 DC 实例提供身份、数据库、文件、消息、AI 代理、RTC/白板、支付等模块
- 支持钱包登录、EIP-712 签名、NFT 账号绑定，登录方式含微信/手机号/密码
- ThreadDB 用户私有数据库与带权限体系的共享 KeyValue 存储
- dc.aiproxy 提供流式模型调用、MCP、异步资源与实时语音

## 适用场景

- 构建无需自建服务器的去中心化 DApp
- 为应用添加钱包登录与用户私有数据同步
- 在浏览器应用中接入 AI 代理与实时通信能力

## 场景标签

 · 领域:去中心化 Web 开发

## 证据(README 行号)

> L3: `web-dc-api` 是面向浏览器的去中心化应用 SDK。它把钱包身份、用户私有数据库、共享 KeyValue、文件、评论、消息、AI 代理、实时通信、白板和支付能力统一在一个 `DC` 实例中。
> L21: |AI 与 MCP|`dc.aiproxy`|流式模型调用、MCP、异步资源、实时语音|`DoAIProxyCall`、`GenerateAndPollAIResource`|服务配置和用户授权|

## 星数曲线

```mermaid
xychart-beta
    title "dcnetio/web-dc-api 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-16", "2026-12-04", "2026-12-09"]
    y-axis "stars" 743 --> 824
    line [817, 818, 749, 749]
```

2026-11-10 817 → 2026-12-09 749（-68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `9c6e2b236096` · [字段定义](../../DATASET.md)*
