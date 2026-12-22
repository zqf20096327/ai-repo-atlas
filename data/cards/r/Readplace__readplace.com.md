# Readplace/readplace.com

⭐ 30 · TypeScript · 推送 2026-12-21 · [GitHub](https://github.com/Readplace/readplace.com) · [官网](https://readplace.com/) · 个人维护

**免费 read-it-later 应用：保存文章稍后阅读，无第三方跟踪**

面向个人读者的稍后读应用，用于保存文章、AI 研究来源与邮件链接，标榜无第三方跟踪。技术上以超媒体为核心：同一 URL 空间通过内容协商同时服务浏览器（HTML）与浏览器扩展（Siren），服务端渲染、无客户端状态库；异步任务采用 Command→Event 架构，部署在 AWS 托管服务上（Lambda/DynamoDB/EventBridge），用 Pulumi 管理。开发流程中以 Claude 作为 CI Agent 审查 PR、修复 CI、合并冲突。提供 pnpm 安装依赖与 Playwright E2E 测试套件。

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

- 同一 URL 空间经内容协商同时服务浏览器与扩展（HTML/Siren）
- SSR + 表单提交，零客户端 JavaScript 也可工作
- 基于 AWS 托管服务的 Command→Event 异步架构，Pulumi 部署
- Claude 作为 CI Agent 审查每个 PR 并可响应 @claude 评论

## 适用场景

- 保存文章和阅读来源，等有空时再读
- 替代带第三方跟踪的稍后读服务
- 研究超媒体与 serverless 架构的工程实践

## 场景标签

 · 领域:阅读/生产力工具

## 证据(README 行号)

> L3: A free read-it-later app. Save articles, read them later. Built from a personal reading system refined over 10 years
> L43: Claude reviews every PR, fixes CI failures, resolves merge conflicts, and applies high-priority review comments — a

## 星数曲线

```mermaid
xychart-beta
    title "Readplace/readplace.com 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-23 30 → 2026-12-22 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a3a2b951decc` · [字段定义](../../DATASET.md)*
