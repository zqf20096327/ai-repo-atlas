# LuD1161/codex-review-skill

⭐ 12 · MIT · 推送 2026-05-23 · [GitHub](https://github.com/LuD1161/codex-review-skill) · [官网](https://aseemshrey.in/blog/claude-codex-iterative-plan-review/) · 个人维护

**让 Claude Code 与 Codex CLI 相互审查的 Claude 插件**

一个 Claude Code 插件，将用户的实现计划与会话内代码变更发送给 OpenAI Codex CLI 进行多轮迭代审查：Claude 根据 Codex 反馈自动修订，循环直到 Codex 通过，最大轮数默认 5 以防止死循环。提供 /codex-review:plan 与 /codex-review:code 两个技能，Codex 沙箱默认只读（可读代码库但不可写入），可按调用指定覆盖模型。运行需已安装并认证 Claude Code 与 Codex CLI，并配置 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能：/codex-review:plan（审查计划）与 /codex-review:code（审查会话内代码变更）
- 多轮循环审查，默认最多 5 轮防止无限循环
- Codex 沙箱默认 read-only，只能读代码库不可写
- 支持通过参数覆盖默认模型（如 o4-mini）

## 适用场景

- 提交实现计划前先让 Codex 审查并自动修订
- 对当前会话的 git diff 代码改动做迭代审查与修复
- 在 Claude Code 工作流中引入第二个模型作为审查方

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: A Claude Code plugin that sends your plans and code to OpenAI Codex CLI for **iterative, multi-round review**. Clau
> L27: - **Claude Code** — installed and authenticated
> L28: - **OpenAI Codex CLI** — `npm install -g @openai/codex`

## 星数曲线

```mermaid
xychart-beta
    title "LuD1161/codex-review-skill 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-20", "2026-12-22"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-22 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `fd45c4d99d73` · [字段定义](../../DATASET.md)*
