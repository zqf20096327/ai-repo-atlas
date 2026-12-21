# sx4im/skillcheck

⭐ 33 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sx4im/skillcheck) · [官网](https://skillcheck.page) · 个人维护

**为 AI agent 技能与提示词做盲测 A/B 评测的 CLI 工具**

SkillCheck 对 SKILL.md、.cursorrules、CLAUDE.md、copilot-instructions 等 Markdown 格式的 agent 指令做盲测：同一组任务在有/无该指令两种条件下运行，按通过率差值与 1,000 次重采样置信区间给出 HELPS/HARMS/PLACEBO 判定。支持固定任务套件、确定性评分规则、离线审计与修复、CI 质量门禁与仓库徽章验证。提供 demo 模式无需 provider key，可接入本地运行时或云端账号。Node ≥20，npm 全局安装。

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

- 有/无指令双条件盲测，95% 置信区间判定 HELPS/HARMS/PLACEBO
- 支持 Cursor、Claude Code、GitHub Copilot 等多种规则文件格式
- 本地模型评测：检测 Ollama/LM Studio/vLLM 的默认 localhost 端口
- CI 集成：PR 上的质量门禁与 SARIF 上传、Verified 徽章

## 适用场景

- 验证新写的 SKILL.md 是否真的提升模型通过率
- 在 CI 中对技能文件改动做质量门禁
- 检测提示词中的安慰剂或有害指令
- 对比技能堆栈加入/移除某条指令的差异

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L14: SkillCheck runs the same tasks with and without your instructions, then measures the difference in pass rate. Use a
> L116: 2. **Run both conditions.** The same runner answers each prompt with and without the skill for each trial. The sta
> L118: 4. **Compare pass rates.** SkillCheck subtracts the baseline rate and resamples the paired trials 1,000 times to c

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9b1773d370d5` · [字段定义](../../DATASET.md)*
