# sharpapi/sharpapi-laravel-client

⭐ 43 · PHP · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sharpapi/sharpapi-laravel-client) · [官网](https://sharpapi.com) · 组织维护

**已弃用的 SharpAPI AI 自动化服务 Laravel SDK 客户端**

面向 Laravel 的 SharpAPI 云端 AI API 客户端包，通过 Composer 安装后以服务类/Facade 调用异步任务式接口：分发任务、轮询状态（默认每 10 秒、最长 180 秒）、获取 JSON 结果。功能覆盖电商（商品介绍、评论情感、分类、感谢邮件）、内容营销（翻译、改写、校对、摘要、关键词、SEO 标签、垃圾/电话/邮箱检测）、HR（简历解析、职位描述、相关技能）、旅游酒店分类等，支持 80 种语言。该包已声明弃用，由多个拆分的专项替代包接替，需注册 SharpAPI.com 获取 API key。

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

- 异步任务模式：分发任务后轮询状态 URL 并返回统一 JSON 格式
- 覆盖电商、内容营销、HR、旅游酒店等场景的 API 端点
- 支持 80 种语言的内容与数据分析接口
- 已弃用，官方拆分为约 20 个专项 Laravel 替代包

## 适用场景

- 在 Laravel 应用中批量生成商品介绍、分类与评论情感报告
- 自动化解析简历并匹配职位描述
- 对内容做翻译、摘要、关键词与 SEO 标签生成

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: # ⚠️ DEPRECATED - SharpAPI Laravel Client SDK
> L89: composer require sharpapi/sharpapi-laravel-client
> L151: We recommend you to use Laravel queuing system to optimize dispatched jobs

## 星数曲线

```mermaid
xychart-beta
    title "sharpapi/sharpapi-laravel-client 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-11-25 43 → 2026-12-24 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8e3fa44a545b` · [字段定义](../../DATASET.md)*
