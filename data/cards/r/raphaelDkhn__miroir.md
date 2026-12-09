# raphaelDkhn/miroir

⭐ 44 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/raphaelDkhn/miroir) · [官网](miroir.mintlify.site) · 个人维护

**把产品 Docker 镜像封装成 agent RL 环境的工具**

Miroir 将产品的 Docker 镜像转换为 Harbor RL 环境：通过 bake 在构建时向镜像植入种子数据，每个 Harbor trial 启动产品容器与 agent 容器，agent 通过产品自身 API 操作；结束后 collect 记录变化的数据库行、发出的邮件与 HTTP 调用，grade 在独立 verifier 中按任务的 SQL 检查与允许变更范围打分，范围外变更计为 harm。提供 check 验证 grader、draft 生成初始评分规范，附 Gitea 封装示例（120 个任务）与 Claude Code 插件。需 Docker（buildx）与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从产品镜像生成带种子数据的 Harbor RL 环境
- grader 读取 API 之下的真实变更（数据库行、邮件、HTTP 调用）
- 范围外变更计为 harm，与 reward 并列报告
- 提供 Claude Code 插件供编码 agent 使用

## 适用场景

- 把自有产品封装成 agent RL 训练与评估环境
- 验证 grader 能否区分参考解与错误解（probe 检测）
- 对 agent 在产品上的操作范围做边界检查

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **Turn a product into an agentic RL environment**
> L10: Harbor already runs agents, sandboxes and jobs. Miroir adds the two pieces it lacks: a product
> L43: 4. `miroir grade` scores that record in Harbor's separate verifier, using the SQL checks and

## 星数曲线

```mermaid
xychart-beta
    title "raphaelDkhn/miroir 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-30", "2026-12-05", "2026-12-09"]
    y-axis "stars" 36 --> 45
    line [37, 40, 41, 42, 43, 44, 44]
```

2026-11-16 37 → 2026-12-09 44（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `b8e56da84b08` · [字段定义](../../DATASET.md)*
