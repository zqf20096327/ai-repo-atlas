# dcnetio/web-dc-api

⭐ 509 · JavaScript · 推送 2026-12-17 · [GitHub](https://github.com/dcnetio/web-dc-api) · 组织维护 · 中文 README

**面向浏览器开发的去中心化 Web 应用 SDK，无需自建服务器**

web-dc-api 是一个面向浏览器的去中心化应用 SDK，将钱包身份登录、用户私有数据库（ThreadDB）、共享 KeyValue 存储、加密文件、评论、消息箱、实时通信、音视频、白板、支付和缓存等能力整合在单一 DC 实例中。运行目标是现代浏览器，要求 ES2020、Web Crypto、IndexedDB 与 WebSocket；包入口依赖 window，SSR 框架须从客户端组件加载。通过 npm/pnpm/yarn 安装，也提供 CDN 版本，文档给出 React/Next.js/Nuxt 接入示例与错误返回、生命周期约定。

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

- 钱包登录与用户私有 ThreadDB、共享 KeyValue、加密文件等数据能力统一在 DC 实例
- 提供 AI 代理模块（dc.aiproxy）：流式模型调用、MCP、异步资源、实时语音
- 支持 RTM 在线消息、RTC 音视频会议与协作白板，配合 Token 服务使用
- 提供 ESM/CommonJS/TypeScript 类型及 Service Worker 文件流读取

## 适用场景

- 无需自建后端开发带用户账号与数据存储的 DApp
- 在去中心化应用中接入流式 AI 模型调用与 MCP
- 构建带实时聊天、音视频或协作白板的网页应用
- 通过钱包实现免服务器托管账号的登录体系

## 场景标签

 · 领域:Web3/去中心化应用开发

## 证据(README 行号)

> L3: `web-dc-api` 是面向浏览器的去中心化应用 SDK。它把钱包身份、用户私有数据库、共享 KeyValue、文件、评论、消息、AI 代理、实时通信、白板和支付能力统一在一个 `DC` 实例中。
> L21: |AI 与 MCP|`dc.aiproxy`|流式模型调用、MCP、异步资源、实时语音|`DoAIProxyCall`、`GenerateAndPollAIResource`|服务配置和用户授权|

## 星数曲线

```mermaid
xychart-beta
    title "dcnetio/web-dc-api 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-04", "2026-12-16", "2026-12-18"]
    y-axis "stars" 479 --> 848
    line [818, 749, 510, 509]
```

2026-11-19 818 → 2026-12-18 509（-309）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4f9f744cb04a` · [字段定义](../../DATASET.md)*
