# schaefersoft/laravel-llms-txt

⭐ 11 · PHP · MIT · 推送 2026-09-04 · [GitHub](https://github.com/schaefersoft/laravel-llms-txt) · 个人维护

**为 Laravel 应用生成 llms.txt 供 AI 爬虫读取站点结构**

一个 Laravel 包，按 llmstxt.org 规范自动生成 /llms.txt 与可选的 llms-full.txt：零配置模式下从全部已注册 GET 路由生成，支持通配符排除内部路由；自定义模式下通过 configure 回调以流式 API 定义标题、分区与条目，可映射 Eloquent 模型集合。提供静态文件生成的 Artisan 命令（llms:generate / llms:clear）、多语言本地化路由、输出缓存与写文件系统磁盘（含 s3）。要求 PHP 8.2+ 与 Laravel 10-13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置从注册 GET 路由自动生成 llms.txt，支持通配符排除路由
- 自定义 configure 回调与 fluent API，支持模型集合映射条目
- Artisan 命令生成静态文件，可写入 public/ 或文件系统磁盘（如 s3）
- 多语言：locale 前缀路由（/en/llms.txt）与翻译内容支持

## 适用场景

- 让 AI 模型和 LLM 爬虫了解 Laravel 站点的页面结构
- 为多语言站点生成各语言版本的 llms.txt
- 定时任务生成静态 llms-full.txt 并缓存内容

## 场景标签

 · 领域:Web 开发/SEO 工具

## 证据(README 行号)

> L7: Automatically generate `llms.txt` and `llms-full.txt` files for your Laravel application — helping AI models underst
> L18: composer require schaefersoft/laravel-llms-txt

## 星数曲线

```mermaid
xychart-beta
    title "schaefersoft/laravel-llms-txt 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-17 10 → 2026-12-22 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2666c2bdfde7` · [字段定义](../../DATASET.md)*
