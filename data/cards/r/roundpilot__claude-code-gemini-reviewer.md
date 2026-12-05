# roundpilot/claude-code-gemini-reviewer

⭐ 4 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/roundpilot/claude-code-gemini-reviewer) · [官网](https://github.com/roundpilot/claude-code-gemini-reviewer#readme) · 个人维护

**Claude Code 插件：让 Gemini 与 Claude 并行做第二审阅者**

以 Claude Code 插件形式运行：当 Claude 审阅设计文档、计划或代码时，通过 Google 账号调用 Antigravity 的 agy CLI，在同一提交的临时 git worktree 中以只读方式运行 Gemini 审查，随后合并两份发现列表并标注各条目来源。支持 /code-review、/security-review 等 review skill 自动触发，也可手动调用；含 30 分钟超时、配额检测与失败降级（Claude 单独继续）。依赖 Python 3.10+、git 与本地 agy 会话，不适用于云端会话。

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

- Claude 与 Gemini 并行审查，输出合并列表并标注发现来源
- 只读审查：在临时 git worktree 中运行，结束后删除
- 任何 Claude Code workflow 中自动触发，Gemini 不可用时静默跳过
- 可选模型与推理等级（-low/-medium/-high/-xhigh）经环境变量配置

## 适用场景

- 代码提交前同时获得两个模型家族的审查意见
- 对设计文档与分支计划做第二模型复核
- 利用 superpowers 插件在各阶段自动加入 Gemini 审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Claude reviews your work. Gemini reviews it too, at the same time, through your own Google account. You get one mer
> L209: 3. It runs `agy` headless on the configured Gemini model (by default **Gemini 4 Neon, High**) in **plan mode**. Ge

## 星数曲线

```mermaid
xychart-beta
    title "roundpilot/claude-code-gemini-reviewer 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-05 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `122e0124414c` · [字段定义](../../DATASET.md)*
