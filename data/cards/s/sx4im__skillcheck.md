# sx4im/skillcheck

⭐ 33 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sx4im/skillcheck) · [官网](https://skillcheck.page) · 个人维护

**对 AI agent 技能与提示词做盲测 A/B 评估的 CLI 工具**

SkillCheck 以 CLI 形式对 SKILL.md、.cursorrules、CLAUDE.md、系统提示等 Markdown 指令文件运行盲测：同一组任务在有/无该指令两种条件下由同一 runner 作答，按通过率差值计算 95% 置信区间，输出 HELPS/HARMS/PLACEBO 判定。支持固定任务套件（含确定性评分规则）、断点续跑、matrix/verify/compose/audit/fix 子命令、CI 质量门禁与 SARIF 上报，并可生成仓库徽章。面向编写 agent 技能与提示词的开发者。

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

- 有/无指令双条件盲测，配对重采样 1,000 次计算 95% 区间
- 支持 Cursor、Claude Code、GitHub Copilot 等多种指令文件格式
- 固定任务套件支持 includes/excludes/regex 确定性评分，无需模型评分器
- 提供 GitHub Actions 质量门禁、SARIF 审计上报与 Verified 徽章流程

## 适用场景

- 发布 SKILL.md 前检测安慰剂式或有害指令
- 技能修改后在 CI 中重复运行同一评估套件
- 对比不同模型 runner 下的技能效果矩阵

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L14: SkillCheck runs the same tasks with and without your instructions, then measures the difference in pass rate. Use a
> L66: If Ollama, LM Studio, or vLLM is running on its default localhost port and has a model available, setup can connect

## 星数曲线

```mermaid
xychart-beta
    title "sx4im/skillcheck 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-30", "2026-12-07", "2026-12-15", "2026-12-21"]
    y-axis "stars" 29 --> 34
    line [31, 30, 31, 32, 33, 33]
```

2026-11-22 31 → 2026-12-21 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cafe3d71d9be` · [字段定义](../../DATASET.md)*
