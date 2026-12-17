# marceloeatworld/falai-php

⭐ 10 · PHP · 推送 2026-11-15 · [GitHub](https://github.com/marceloeatworld/falai-php) · 个人维护

**PHP/Laravel 开发者调用 fal.ai 托管 AI 模型的 SDK**

基于 Saloon v4 构建的 fal.ai 平台 PHP 客户端，兼容 Laravel 与原生 PHP。提供同步 run、SSE 流式 stream、队列异步提交与自动轮询 subscribe、webhook 回调四种调用方式；支持 ED25519 签名的 webhook 验证、文件上传到 fal.ai CDN、文件生命周期与访问控制、模型目录检索与价格查询、回退模型链和自定义 Base URL。要求 PHP 8.2+，webhook 验证可选依赖 ext-sodium。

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

- queue 异步工作流：submit/subscribe 自动轮询与 SSE 状态流
- ED25519 webhook 签名验证（JWKS 缓存 24 小时）
- 文件上传（>90MB 分片）与 ObjectLifecycle 过期/私有访问控制
- Laravel 服务容器集成与依赖注入支持

## 适用场景

- 在 Laravel 项目中接入 fal.ai 的 Flux/Stable Diffusion 图像生成
- 长时间运行的模型任务用队列提交并通过 webhook 接收结果
- 上传本地图片给图生图模型并控制产物文件的留存时长

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: #1 PHP client for the fal.ai serverless AI platform, compatible with Laravel and native PHP, built on Saloon v4.
> L40: For long-running models, use the queue to submit jobs and retrieve results later.

## 星数曲线

```mermaid
xychart-beta
    title "marceloeatworld/falai-php 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-17 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1d07b4144071` · [字段定义](../../DATASET.md)*
