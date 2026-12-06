# Nour-yahyaoui/think

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Nour-yahyaoui/think) · [官网](think-rqpl.onrender.com) · 个人维护

**阿语优先的算法交互学习平台，含课程创作后台**

用 Rust 编写的阿拉伯语算法学习平台：排序课程配逐步动画可视化（颜色编码数值、比较/放置状态标记、键盘与速度控制），RTL 混排文本用 <bdi> 隔离保证方向正确。内置 /admin 内容控制台（ADMIN_KEY 门控的三栏编辑器与 JSON CRUD API），课程在空数据库时自动播种。支持 Docker 内存演示模式或 Postgres 持久化，认证含 demo 登录与 Google/GitHub OAuth。注意：PolyForm Noncommercial 许可仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 排序算法逐步动画可视化，含计数器与速度控制
- RTL 正确的阿语/拉丁混排（bdi 隔离 + bidi-kit）
- ADMIN_KEY 门控的课程创作后台，HTML+CSS+JS 单文档课程
- 单 Rust 二进制、无前端构建步骤；支持 Docker 演示与 Postgres 模式

## 适用场景

- 用阿拉伯语学习排序算法的原理、复杂度与代码
- 通过后台创作并预览自己的交互课程内容
- 以内存演示模式快速本地运行体验平台

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: An Arabic-first algorithm learning platform built in Rust: interactive
> L37: *خوارزميات الترتيب* — a free, five-lesson Arabic course covering
> L95: │   ├── src/            axum app: auth, admin console, /learn views, seeding


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `065619e65ed9` · [字段定义](../../DATASET.md)*
