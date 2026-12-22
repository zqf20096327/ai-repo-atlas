# leehanchung/SMILE-factory

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/leehanchung/SMILE-factory) · 个人维护

**合成数据生成与智能体训练评测的单体工厂仓库**

该仓库将九个模块组织为同一流水线：合成深度研究任务生成（tools/datagen）、BenchFlow 智能体评测、共享 agent 循环库（dr_agent）、搜索工具 HTTP 服务、slime RL 训练配方、LoRA+PEFT SFT 训练配方、Mac 本地助手、Discord 编排器与共享基础设施。核心闭环为任务生成→评测→RL 训练。文档主体覆盖 delulu 编排器的部署：Discord 网关经 SQLite 会话管理分发到 Modal 沙箱运行 Claude Code，含 DigitalOcean 部署、Ruff/CI/CD 与回滚流程。需要 Python 3.14、uv、Modal 账户与 Claude 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务生成→评测→RL 训练的合成数据闭环，共享 dr_agent 库
- delulu：Discord 网关 → Modal 沙箱 → Claude Code 的编排链路
- 含 LoRA+PEFT SFT 与 slime RL 两个训练配方
- 完整 CI/CD、pre-commit 与 owner 门控部署流程

## 适用场景

- 为智能体批量生成深度研究任务并评测轨迹
- 搭建 RL/SFT 训练与评测一体的流水线
- 部署一个owner 专属的 Discord Claude Code 机器人

## 场景标签

`编码 Agent` `模型评测` `微调` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L10: factory for **manufacturing synthetic data to push AI further** — generate tasks,
> L18: |Task generation|`tools/datagen`|synthetic deep-research task gen|
> L22: |RL training|`training/rl_deepresearch`|slime RL recipe|

## 星数曲线

```mermaid
xychart-beta
    title "leehanchung/SMILE-factory 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 105 --> 107
    line [106, 106]
```

2026-11-23 106 → 2026-12-22 106（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 low · 依据 README sha `c9daef1eb695` · [字段定义](../../DATASET.md)*
