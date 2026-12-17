# dcnetio/web-dc-api

⭐ 510 · JavaScript · 推送 2026-12-12 · [GitHub](https://github.com/dcnetio/web-dc-api) · 组织维护 · 中文 README

**给浏览器 DApp 开发者的去中心化应用 SDK：钱包登录、存储、消息一体化**

面向浏览器的去中心化 Web SDK，把钱包身份登录、用户私有 ThreadDB、共享 KeyValue、加密文件、评论、离线/实时消息、RTC 音视频、白板、支付和分布式缓存统一在单个 DC 实例中。运行目标是现代浏览器而非 Node.js 服务端，要求 ES2020、Web Crypto、IndexedDB 与 WebSocket，SSR 框架需从客户端组件加载。提供 ESM/CommonJS/TypeScript 入口及 React 接入示例。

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

- 统一 DC 实例集成钱包登录、用户数据库、共享存储、文件、消息与支付等模块
- 私有数据 ThreadDB 与多用户 KeyValue/共享 KeyValue 三类数据边界可选
- 文件模块支持加密上传、CID 下载、目录遍历与可 seek 流式读取
- 微信内置浏览器 H5 登录流程支持，含授权中转与回跳恢复

## 适用场景

- 无需自建后端构建 DApp，用钱包登录和用户私有数据库承载业务数据
- 多人应用中做排行榜、共享配置等跨用户数据共享与权限管理
- 在去中心化应用中集成加密文件存储、评论时间线与实时消息

## 场景标签

 · 领域:Web3/去中心化应用开发

## 证据(README 行号)

> L3: `web-dc-api` 是面向浏览器的去中心化应用 SDK。它把钱包身份、用户私有数据库、共享 KeyValue、文件、评论、消息、AI 代理、实时通信、白板和支付能力统一在一个 `DC` 实例中。
> L21: |AI 与 MCP|`dc.aiproxy`|流式模型调用、MCP、异步资源、实时语音|`DoAIProxyCall`、`GenerateAndPollAIResource`|服务配置和用户授权|
> L40: - SDK 的主要运行目标是现代浏览器，而不是纯 Node.js 服务端。

## 星数曲线

```mermaid
xychart-beta
    title "dcnetio/web-dc-api 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-04", "2026-12-16", "2026-12-17"]
    y-axis "stars" 480 --> 848
    line [818, 749, 510, 510]
```

2026-11-18 818 → 2026-12-17 510（-308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a02aa3ea8334` · [字段定义](../../DATASET.md)*
