# gleasonzheng-jpg/prompt-enhancer

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/gleasonzheng-jpg/prompt-enhancer) · 个人维护 · 中文 README

**给 coding agent 用的提示词增强 Skill：保留原意改写为可执行规格**

以 SKILL.md 形式安装到 agent 技能目录的提示词增强工具，将模糊提示词改写为结构化规格（任务、约束、输出格式、验收标准），不改写用户意图、不虚构事实，未知项以【待确认】占位。提供 Auto 与 Full Review 两种模式、三级强度与多类模板，附纯 Python 标准库的确定性校验脚本检查块顺序、占位符与膨胀上限。本体无外部网络调用与遥测，需配合已安装的 agent CLI 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模式：全局规则触发的 Auto 模式与 /增强 触发的 5 步 Full Review 流水线
- 防幻觉护栏：未知项全部标记为【待确认：…】，不编造 URL、依赖或需求
- 纯 Python 3 标准库的 validate_output.py 确定性自检（退出码 0/1）
- 可配置 light/standard/deep 层级与 local-only/redact 隐私模式

## 适用场景

- 在 Claude Code / Gemini CLI 里执行任务前先把模糊需求改写成可执行规格
- 对敏感提示词先做 redact 脱敏再发给模型
- 用独立校验脚本批量检查增强结果的格式合规性

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An AI Agent Skill (`SKILL.md`) that rewrites vague prompts into clear, executable specs without altering user inte
> L14: Most prompt optimizers over-rewrite your request — adding unasked goals, changing technical names, or guessing miss

## 星数曲线

```mermaid
xychart-beta
    title "gleasonzheng-jpg/prompt-enhancer 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `16c606941266` · [字段定义](../../DATASET.md)*
