# mdelapenya/sbx-workshop

⭐ 14 · MIT · 推送 2026-09-02 · [GitHub](https://github.com/mdelapenya/sbx-workshop) · [官网](https://docs.docker.com/ai/sandboxes/) · 个人维护

**动手教程：在 Docker 沙箱中安全驱动编码 agent 构建真实应用**

一个 hands-on workshop 教程仓库，教学如何在 Docker Sandbox（隔离 microVM）中运行编码 agent：覆盖安装 sbx、以 --app-name 隔离 daemon、用 sbx policy 逐域开放网络、sbx secret 注入宿主侧密钥、端口转发、挂载 fetch MCP server、在沙箱内 Docker daemon 运行 Redis 并以 Testcontainers/Playwright 测试、以及从 T3 Code 或终端切换 harness。学员通过提示词从零构建一个 Next.js + TypeScript 的 TMDB 趋势电影仪表盘；仓库含分步 docs 与 solutions 参考分支。需 macOS ARM/Windows 11/Ubuntu KVM、Claude 账户或 ANTHROPIC_API_KEY、TMDB token 及 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分步教程：隔离 daemon、网络策略、密钥注入、端口转发、MCP 挂载等沙箱工作流
- 通过提示词从零生成 Next.js + TS 应用，应用仅作教学载体
- solutions 分支提供成品实现作对照参考
- 演示 Testcontainers 集成测试与 Playwright GUI 测试跑在沙箱内 daemon

## 适用场景

- 学习如何安全地让编码 agent 自主安装依赖、起服务器、迭代代码
- 了解 Docker Sandbox 的网络策略与密钥隔离机制
- 为团队组织 agent 辅助开发的实操培训

## 场景标签

`教程课程` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: > A hands-on workshop.
> L18: leave knowing how to build anything with an agent — safely, and fast.
> L104: |1|Install and Log In|Install `sbx`, isolate the workshop's daemon with `--app-name`, log in, pick Balanced, get a

## 星数曲线

```mermaid
xychart-beta
    title "mdelapenya/sbx-workshop 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-29 12 → 2026-12-25 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d002ef59d9ac` · [字段定义](../../DATASET.md)*
