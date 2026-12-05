# pihedy/laravel-cobol

⭐ 210 · COBOL · MIT · 推送 2026-12-04 · [GitHub](https://github.com/pihedy/laravel-cobol) · [官网](https://pihedy.github.io/laravel-cobol/) · 个人维护

**为开发者提供的 COBOL 版 Laravel 风格 Web 框架（讽刺项目）**

基于 GnuCOBOL 的仿 Laravel Web 框架，README 明确声明这是非官方讽刺项目，与 Laravel 无关联。提供路由、ORM（VSAM 索引文件/计划中的 DB2）、中间件、Blade 模板、依赖注入（CALL...USING）等 Laravel 对应概念，经 lighttpd + CGI 前控制器运行，每请求一个进程。面向想体验该移植项目的开发者，安装依赖 Docker 与 Git，镜像内置 GnuCOBOL 编译器。设计上假定代码由 AI agent 生成。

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

- 复刻 Laravel 概念：路由、Eloquent 风格模型、中间件、Blade、ABEND 错误页
- Docker 镜像内置 GnuCOBOL 3.1 与 lighttpd，无需自装编译器
- ./cobtisan 提供 serve/route:list/build/benchmark 等命令
- 自带基准测试脚本与结果输出（benchmarks/RESULTS.md）

## 适用场景

- 想在本地 Docker 里跑一个 COBOL Web 框架示例
- 通过对比基准测试了解 COBOL 与 PHP 实现的运行数据
- 作为 Laravel 移植系列项目的成员进行查看或贡献

## 场景标签

 · 领域:Web 开发/框架（戏仿项目）

## 证据(README 行号)

> L36: > **Laravel for COBOL is an unofficial, satirical project.** It is not affiliated with, endorsed by, or connected t
> L82: - 🤖 **AI-powered development workflows** — the only way anyone will write this
> L270: Laravel for COBOL is designed to be written by AI agents from day one. For the best results:


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `97fbf8397d06` · [字段定义](../../DATASET.md)*
