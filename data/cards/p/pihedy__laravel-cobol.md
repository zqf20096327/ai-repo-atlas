# pihedy/laravel-cobol

⭐ 272 · COBOL · MIT · 推送 2026-12-08 · [GitHub](https://github.com/pihedy/laravel-cobol) · [官网](https://pihedy.github.io/laravel-cobol/) · 个人维护 · 中文 README

**把 Laravel 开发体验移植到 COBOL 的恶搞性 Web 框架**

自称非官方讽刺项目的全栈 Web 框架，将 Laravel 的路由、Eloquent 模型、中间件、Blade 模板、Cobtisan 命令行等概念以 COBOL 语法实现，数据默认存于 GnuCOBOL 索引文件。运行时基于 Docker（镜像内置 GnuCOBOL 3.1 与 lighttpd），通过 git clone 后以 ./cobtisan serve 启动。项目宣称面向 AI agent 编码时代设计，提供 benchmark 命令与 Laravel (PHP) 的性能对比数据，采用 MIT 许可。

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

- 以 COBOL 实现 Laravel 风格路由、模型、中间件与 Blade 模板
- Docker 镜像内置 GnuCOBOL 3.1 与 lighttpd，clone 后即可运行
- 内置 ./cobtisan benchmark，与 Laravel (PHP) 做同配置对比测试
- 提供 RACF 兼容鉴权、VSAM 风格文件存储等主机式组件

## 适用场景

- 体验以 COBOL 编写 Web 应用的完整框架流程
- 复现或扩展其与 Laravel 的性能对比基准
- 作为 AI agent 生成代码的练习项目使用

## 场景标签

 · 领域:Web 开发框架（讽刺项目）

## 证据(README 行号)

> L42: > **Laravel for COBOL is an unofficial, satirical project.** It is not affiliated with, endorsed by, or connected t
> L50: Laravel for COBOL is a modern, **AI-first, full-stack web framework** built on over six decades of proven enterpris
> L88: - 🤖 **AI-powered development workflows** — the only way anyone will write this

## 星数曲线

```mermaid
xychart-beta
    title "pihedy/laravel-cobol 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 204 --> 276
    line [210, 220, 225, 244, 266, 270]
```

2026-12-05 210 → 2026-12-12 270（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f23ce49a6a28` · [字段定义](../../DATASET.md)*
