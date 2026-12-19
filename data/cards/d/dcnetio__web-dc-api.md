# dcnetio/web-dc-api

⭐ 469 · JavaScript · 推送 2026-12-18 · [GitHub](https://github.com/dcnetio/web-dc-api) · 组织维护 · 中文 README

**给前端开发者的去中心化应用 SDK，无需服务器即可构建应用**

面向浏览器的去中心化应用 SDK，将钱包身份、用户数据库、共享 KeyValue、加密文件、评论、消息、AI 代理、实时通信、白板与支付统一在一个 DC 实例中。主要运行目标是现代浏览器（需 ES2020、Web Crypto、IndexedDB、WebSocket），不支持服务端顶层导入，SSR 项目需从客户端组件加载。通过 npm/CDN 分发，提供 ESM、CommonJS 与 TypeScript 类型，附 React 接入示例与三类数据能力的选择指南。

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

- 统一 DC 实例提供认证、数据库、KeyValue、文件、消息、RTC、白板、支付等模块
- AI 代理模块（dc.aiproxy）支持流式模型调用、MCP、异步资源与实时语音
- ThreadDB 用户数据库与共享 KeyValue 提供细粒度权限模型（ThemePermission 枚举）
- 文件模块支持加密上传、CID 下载、可 seek 流与 Service Worker 媒体访问

## 适用场景

- 不搭建服务器就开发带用户登录和数据的 DApp
- 构建需要评论、私信、实时音视频的社区类应用
- 在去中心化存储上管理加密文件与多人共享数据

## 场景标签

 · 领域:去中心化 Web 开发/SDK

## 证据(README 行号)

> L3: `web-dc-api` 是面向浏览器的去中心化应用 SDK。它把钱包身份、用户私有数据库、共享 KeyValue、文件、评论、消息、AI 代理、实时通信、白板和支付能力统一在一个 `DC` 实例中。
> L21: |AI 与 MCP|`dc.aiproxy`|流式模型调用、MCP、异步资源、实时语音|`DoAIProxyCall`、`GenerateAndPollAIResource`|服务配置和用户授权|
> L40: - SDK 的主要运行目标是现代浏览器，而不是纯 Node.js 服务端。

## 星数曲线

```mermaid
xychart-beta
    title "dcnetio/web-dc-api 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 479 --> 848
    line [818, 749, 510, 509, 509]
```

2026-11-20 818 → 2026-12-19 509（-309）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5f4f84b25848` · [字段定义](../../DATASET.md)*
