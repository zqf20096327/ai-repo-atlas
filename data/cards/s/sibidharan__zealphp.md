# sibidharan/zealphp

⭐ 73 · PHP · MIT · 推送 2026-11-10 · [GitHub](https://github.com/sibidharan/zealphp) · [官网](https://php.zeal.ninja) · 个人维护

**让现有 PHP 代码以常驻服务器方式运行的 HTTP 框架**

基于 OpenSwoole 的 PHP HTTP 服务器框架，PHP 本身作为常驻 HTTP 服务器运行，提供 WebSocket、SSE、协程、共享内存（Store/Counter）、定时器与任务工作器等原语。主打 coroutine-legacy 兼容运行时：传统请求式 PHP 代码（$_GET/$_SESSION/header/exit 等）经 ext-zealphp 函数覆盖后在协程并发下不变运行，并支持逐文件迁移现有 PHP 应用。提供 30+ PSR-15 内置中间件、文件式 REST（ZealAPI）与模板组件。当前为 v0.4.x alpha，API 在 v1.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- coroutine-legacy 兼容运行时：传统 PHP 代码在协程并发下不变运行
- 内置 WebSocket、SSE、协程、共享内存、定时器等异步原语
- 30+ PSR-15 内置中间件，覆盖常见 Apache/nginx 行为
- 支持 WordPress 等现有 PHP 应用的兼容模式迁移

## 适用场景

- 为现有 PHP 应用补充 WebSocket/SSE 实时能力
- 将传统 PHP 项目逐文件迁移到协程运行时
- 用纯 PHP 替代 Node/Go sidecar 做实时服务

## 场景标签

 · 领域:Web 开发/后端框架

## 证据(README 行号)

> L3: ZealPHP runs PHP as the HTTP server itself — not a CGI worker behind one. Built on **OpenSwoole**, it ships HTTP, We
> L62: PHP powers ~71% of the web (W3Techs), but the default request-per-process model (PHP-FPM, mod_php) keeps the interp

## 星数曲线

```mermaid
xychart-beta
    title "sibidharan/zealphp 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-21", "2026-11-29"]
    y-axis "stars" 67 --> 74
    line [69, 70, 68, 70, 71, 73, 73]
```

2026-10-27 69 → 2026-11-29 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `46b48840846e` · [字段定义](../../DATASET.md)*
