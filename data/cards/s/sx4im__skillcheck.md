# sx4im/skillcheck

⭐ 33 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/sx4im/skillcheck) · [官网](https://skillcheck.page) · 个人维护

**给 agent 技能与提示词文件做盲测 A/B 评估的 CLI**

Node.js 命令行工具，对 SKILL.md、.cursorrules、CLAUDE.md 等指令文件做受控 A/B 测试：解析文件领域后自动生成任务，在带/不带该指令两个臂上用同一模型运行并做盲评分，输出通过率变化、95% bootstrap 置信区间、token 开销与 HELPS/PLACEBO/HARMS 判定。支持自有 provider key 或本地模型，提供 --json 输出与 GitHub Actions 集成；每次运行任务全新生成，单文件默认上限 1 MiB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 盲评分的双臂 A/B 设计（grader 不知道输出来自哪个臂）
- 1000 次迭代配对 bootstrap 生成效应量与 95% 置信区间
- 支持本地模型（默认 localhost 端口自动连接）与 --json 的 CI 流水线用法
- 提供 audit/doctor/route/compose/fix 等附属命令与 SARIF 输出

## 适用场景

- 发布 SKILL.md 前验证指令是否真的提升模型表现
- 在 CI 中对提示词与规则改动做回归质量门禁
- 检测只增加 token 却无效果或有害的指令

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L14: Point Skillcheck at an instruction file to see whether it helps your model. The CLI generates domain-specific tasks
> L62: If Ollama, LM Studio, or vLLM is running on its default localhost port and has a model available, setup can connect

## 星数曲线

```mermaid
xychart-beta
    title "sx4im/skillcheck 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-30", "2026-12-07", "2026-12-15", "2026-12-17"]
    y-axis "stars" 29 --> 34
    line [31, 30, 31, 32, 33, 33]
```

2026-11-18 31 → 2026-12-17 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `18d65f24d6a8` · [字段定义](../../DATASET.md)*
