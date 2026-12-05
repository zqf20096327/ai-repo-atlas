# dcnetio/web-dc-api

⭐ 749 · JavaScript · 推送 2026-12-04 · [GitHub](https://github.com/dcnetio/web-dc-api) · 组织维护 · 中文 README

**去中心化 Web 开发 SDK：浏览器端集成身份、数据、AI 代理等能力**

面向浏览器的去中心化应用 SDK，把钱包登录、用户私有数据库、共享 KeyValue、加密文件、评论、消息、AI 代理、实时通信、白板和支付统一在一个 DC 实例中。文档覆盖初始化配置、登录选项、ThreadDB Schema 规则、KeyValue 权限枚举、文件分块上传与可 seek 流等内容。要求现代浏览器支持 ES2020、Web Crypto、IndexedDB 与 WebSocket；SSR 框架须从客户端组件加载。AI 能力（dc.aiproxy）依赖服务配置和用户授权，另需 RTC/白板 Token 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 DC 实例提供钱包身份、ThreadDB、KeyValue、文件、RTM/RTC、白板、支付等模块
- dc.aiproxy 提供流式模型调用、MCP、异步资源与实时语音
- 文件模块支持加密上传、CID 下载、目录遍历与可 seek 流读取
- EntityRepository 在 KeyValue 之上提供实体校验与索引查询

## 适用场景

- 构建无需自建服务器的去中心化 DApp
- 为应用接入钱包登录与用户私有数据存储
- 在浏览器应用中调用 AI 代理与 MCP 能力
- 实现多人实时协作（白板、音视频、在线消息）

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
    x-axis ["2026-11-02", "2026-11-16", "2026-12-04", "2026-12-05"]
    y-axis "stars" 743 --> 824
    line [817, 818, 749, 749]
```

2026-11-02 817 → 2026-12-05 749（-68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `64ee1751a084` · [字段定义](../../DATASET.md)*
