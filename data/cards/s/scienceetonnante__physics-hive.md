# scienceetonnante/physics-hive

⭐ 12 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/scienceetonnante/physics-hive) · [官网](https://huggingface.co/spaces/dlouapre/physics-hive-demo) · 个人维护

**让科学家指挥 AI 编码代理攻关理论物理问题的会话框架**

PhysicsHive 组织科学家以领队/贡献者角色驱动编码代理（Claude Code、Codex CLI、OpenCode、Pi）在理论物理或数学问题上自主工作：每轮会话产出 LaTeX 笔记与一页问题清单，领队在 Hugging Face Hub 共享空间的网页应用中作答，下一轮会话优先执行已确认的修改。所有推导、计算与评审以卡片记录，结果须写入共享草稿才视为确立。目前为研究原型，且仅有一人身兼两角色的使用记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话自主运行（默认 20 次子代理派发预算），产出 LaTeX 笔记与一页 debrief
- 每条结果关联 claim 卡、推导、计算与盲评审，全程可溯源到具体代理与模型
- 项目文件与完整记录存于 Hugging Face Hub 私有仓库，网页 Space 中作答评审
- 支持本地工作区模式，无需 Hugging Face 账号

## 适用场景

- 以人机协作方式推进一个理论物理或数学小问题
- 让 AI 会话产出的每条结论都可核验、可溯源
- 在 Hugging Face 空间中管理多人参与的研究项目文件与决策

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L5: PhysicsHive lets a small team of scientists steer AI coding agents (Claude Code, Codex CLI, OpenCode, Pi) on one pro
> L18: 2. A contributor runs `/session-run` in a terminal. The session proposes a brief, by default the first next step; o

## 星数曲线

```mermaid
xychart-beta
    title "scienceetonnante/physics-hive 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-10 12 → 2026-12-11 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `50f81be0d8b9` · [字段定义](../../DATASET.md)*
