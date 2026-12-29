# bjornfix/mcp-abilities-rankmath

⭐ 16 · PHP · 推送 2026-12-13 · [GitHub](https://github.com/bjornfix/mcp-abilities-rankmath) · [官网](https://devenia.com/plugins/mcp-abilities-rankmath/) · 个人维护

**让已用 Rank Math 的 WordPress 站点通过 agent 完成SEO 元数据维护**

一个 WordPress 插件，通过 Abilities API 向经过认证的 MCP agent 暴露 34 个 rankmath/ 操作：读取与更新 SEO 标题、描述、焦点关键词，审计缺失元数据与内链，检查 sitemap 与 404 日志，创建/删除重定向，管理模块与 publisher/schema 设置。写操作基于 WordPress 权限体系（edit_posts、manage_options）并带确认参数；SEO 分数为 Rank Math 存储值，不提供关键词研究或流量数据。安装方式为 ZIP 上传激活，需 WordPress 6.9+、PHP 8.0+、Rank Math SEO 与已配置的 MCP 连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Abilities API 暴露 34 个 rankmath/ 读取与写入操作
- 元数据批量读取、内容 SEO 审计与内链报告
- 404 日志检查与重定向规则创建/删除
- 写操作绑定 WordPress 权限并要求显式确认参数

## 适用场景

- 批量排查多个页面的空 SEO 标题与描述并保存修订
- 站点改版后核查 404 日志并创建对应重定向
- 检查哪些页面缺少内链或未收录进 sitemap
- 更新站点 publisher 与社交资料并回读结构化数据

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Turn an SEO review into a set of changes you can check in WordPress. MCP Abilities - Rank Math lets an authenticated
> L70: - WordPress 6.9 or later, with the native Abilities API available.
> L73: - An MCP connection, such as MCP Expose Abilities, configured for the WordPress user carrying out the work.

## 星数曲线

```mermaid
xychart-beta
    title "bjornfix/mcp-abilities-rankmath 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `298f007a1d66` · [字段定义](../../DATASET.md)*
