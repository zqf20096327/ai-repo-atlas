# Readplace/readplace.com

⭐ 31 · TypeScript · 推送 2027-01-01 · [GitHub](https://github.com/Readplace/readplace.com) · [官网](https://readplace.com/) · 个人维护

**免费 read-it-later 应用：存文章、稍后读、无第三方追踪**

由 js-cookie 作者基于十年个人阅读系统开发的免费稍后读应用，支持保存文章、AI 研究来源和 newsletter 链接。架构上以单一 URL 空间同时服务浏览器（HTML）与浏览器扩展（Siren hypermedia，内容协商分发）；页面服务端渲染，交互全部为表单提交/链接导航，无 React 与客户端状态库。异步任务采用 Command→System→Event 模式，运行在 AWS Lambda/DynamoDB/EventBridge/SQS 等托管服务上，以 Pulumi 管理。开发流程中集成 Claude 作为 agent 自动审查 PR、修 CI、解决冲突。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 URL 空间通过内容协商服务浏览器与扩展（HTML/Siren）
- 无客户端 JS 的 SSR 架构，POST-Redirect-Get，无 React 与 JSON API
- Claude 通过 GitHub Actions 自动审查 PR、修 CI、按 @claude 响应 issue
- 共享文章的 redirect 劫持防护：以重定向落地页为文章身份

## 适用场景

- 保存文章和 newsletter 链接，稍后集中阅读
- 阅读时不想被第三方追踪
- 为 AI 研究收集来源链接

## 场景标签

 · 领域:阅读工具/内容收藏

## 证据(README 行号)

> L3: A free read-it-later app. Save articles, read them later. Built from a personal reading system refined over 10 years
> L7: Built in public, with Claude as a working agent in the pipeline.
> L45: Claude reviews every PR, fixes CI failures, resolves merge conflicts, and applies high-priority review comments — a

## 星数曲线

```mermaid
xychart-beta
    title "Readplace/readplace.com 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-27", "2027-01-02"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-04 30 → 2027-01-02 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `192a1042b1b3` · [字段定义](../../DATASET.md)*
