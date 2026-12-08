# spatie/laravel-openapi-cli

⭐ 43 · PHP · MIT · 推送 2026-11-06 · [GitHub](https://github.com/spatie/laravel-openapi-cli) · [官网](https://spatie.be/open-source) · 组织维护

**把 OpenAPI 规格生成为 Laravel artisan 命令的 PHP 包**

spatie 出品的 Laravel 扩展包：读取 OpenAPI spec（YAML），为每个端点注册独立的 artisan 命令，路径参数、查询参数与请求体以带类型选项的形式暴露；配合 Laravel Zero 可打包为独立 CLI 工具。要求 PHP 8.4.1+ 与 Laravel 13，使用 Symfony YAML 解析 spec 并拒绝重复键；Laravel 11/12 需停留在 1.5.0 版本。README 未给出安装命令，文档在外部站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 API 端点生成对应的 artisan 命令（如 bookstore:get-books）
- 路径/查询参数与请求体映射为带类型的命令选项
- 配合 Laravel Zero 可构建独立 CLI 工具
- Symfony YAML 解析 spec 并拒绝重复映射键

## 适用场景

- 为已有 OpenAPI spec 的 API 快速生成命令行客户端
- 用 Laravel Zero 打包面向某个 API 的独立 CLI 工具

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  Create Laravel commands for your OpenAPI specs
> L14: Turn any OpenAPI spec into dedicated Laravel artisan commands. Each endpoint gets its own command with typed option
> L39: This package requires PHP 8.4.1 or newer and Laravel 13. It uses Symfony YAML 8.1 or newer within the 8.x series fo

## 星数曲线

```mermaid
xychart-beta
    title "spatie/laravel-openapi-cli 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-12-08"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-11-08 42 → 2026-12-08 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f160debf3514` · [字段定义](../../DATASET.md)*
