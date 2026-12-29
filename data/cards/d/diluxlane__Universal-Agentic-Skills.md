# diluxlane/Universal-Agentic-Skills

⭐ 3 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/diluxlane/Universal-Agentic-Skills) · 个人维护

**给构建 LLM agent 的开发者提供的模型无关技能库**

以 Markdown 契约形式组织的 agent 技能库，每个技能声明职责、排除范围与结果校验方式，并带证据支撑的成熟度分级（不声称超过 L3）。包含一个作为路由策略的主技能（归一化请求、路由至最多五个技能、独立验证、输出 VERIFIED/PARTIAL/BLOCKED），及按 17 个领域组织的技能目录。附带结构校验与测试脚本、评估量规与示例。README 声明尚未在任何宿主上验证，目标均列为 UNTESTED。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个技能为 Markdown 契约：职责、排除范围与校验方式
- 主技能作为路由策略：最多路由五个技能并用独立检查验证
- 知识、流程与外部工具分为独立类型
- 提供 validate.py 结构/泄露扫描与测试脚本、评估量规

## 适用场景

- 为自建 agent 挑选带约束与验证流程的技能
- 用路由策略将请求分发到多个技能协同完成
- 参考示例了解技能从需求到发布门的运行过程

## 场景标签

`提示工程` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A modular, model-agnostic library of professional AI agent skills: task routing, multi-skill orchestration, tool wor
> L27: Then hand one `SKILL.md` to your agent. That is the whole install.
> L81: **Nothing is verified on any host yet.** `docs/compatibility.md` lists each target as UNTESTED with the test that w

## 星数曲线

```mermaid
xychart-beta
    title "diluxlane/Universal-Agentic-Skills 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2e88862761de` · [字段定义](../../DATASET.md)*
