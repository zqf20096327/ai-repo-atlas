# pihedy/laravel-cobol

⭐ 279 · COBOL · MIT · 推送 2026-12-08 · [GitHub](https://github.com/pihedy/laravel-cobol) · [官网](https://pihedy.github.io/laravel-cobol/) · 个人维护 · 中文 README

**用 COBOL 仿写 Laravel 的恶搞 Web 框架，主打 AI 代理编写代码**

自称非官方讽刺项目的全栈 Web 框架，将 Laravel 的路由、Eloquent ORM、中间件、Blade、队列等概念用 COBOL（GnuCOBOL 3.1）实现，队列以 JCL 批处理作业形式写入 storage/queue。通过 Docker 镜像运行，内含 GnuCOBOL 编译器与 lighttpd，每个请求由 index.cgi 启动 COBOL 前置控制器进程。README 位置为开发者提供 benchmark 脚本与 Agentic development 流程，声明由 AI 代理生成代码、无需人工理解。DB2 驱动与 IBM Enterprise COBOL 支持标注为 planned。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用 COBOL 实现 Laravel 式路由、ORM、中间件、队列与 Blade 模板
- Docker 镜像内置 GnuCOBOL 3.1 与 lighttpd，无需自行安装编译器
- 提供 ./cobtisan serve/benchmark/test 等 CLI 工具与 JES2 风格队列
- README 声明设计为 AI 代理生成的代码库

## 适用场景

- 体验用 COBOL 编写 Laravel 风格 Web 应用
- 让 AI 代理生成并维护 COBOL 代码
- 在相同 VPS 上对比两套框架的基准性能

## 场景标签

 · 领域:开发工具/编程语言框架

## 证据(README 行号)

> L47: > **Laravel for COBOL is an unofficial, satirical project.** It is not affiliated with, endorsed by, or connected t
> L51: Software development is changing. As AI agents become increasingly capable of writing and maintaining application c
> L316: Laravel for COBOL is designed to be written by AI agents from day one. For the best results:

## 星数曲线

```mermaid
xychart-beta
    title "pihedy/laravel-cobol 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-28", "2026-12-30"]
    y-axis "stars" 204 --> 285
    line [210, 220, 225, 244, 266, 270, 272, 274, 276, 277, 278, 279, 279]
```

2026-12-05 210 → 2026-12-30 279（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5534f24e6786` · [字段定义](../../DATASET.md)*
