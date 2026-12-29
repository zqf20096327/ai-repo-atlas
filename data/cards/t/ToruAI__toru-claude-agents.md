# ToruAI/toru-claude-agents

⭐ 15 · Shell · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ToruAI/toru-claude-agents) · 组织维护

**Claude Code 的 7 角色 AI 协作开发工作流插件**

以 Claude Code 插件或符号链接安装脚本两种方式分发，提供 7 个专家 agent（规划、编码、安全审计、代码库侦察、数据、设计、面向客户写作）与 15 个技能，串成 /dev-cycle → /dev-qa → /dev-security → /dev-rc → /dev-finish 的开发流水线，退出条件由实际运行测试、lint、构建与安全审计的退出码判定。常驻上下文约 900 tokens；含阻止 git push 的钩子与可选的 megg 跨会话记忆（需 Node.js 20+）。门槛由 Claude 执行，并非 CI 强制，可被人工推翻。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 agent + 15 个技能组成机器可验证退出条件的开发流水线
- PreToolUse 钩子机械拦截 git push，发布决定保留给用户
- 会话状态存盘，关闭终端后可恢复；可选 megg 记忆层
- 模型用 opus/sonnet/haiku 别名，可在 agent frontmatter 中修改

## 适用场景

- 在 Claude Code 中端到端实现一个功能并自动跑测试/lint/安全审计
- 让只读的 Scout agent 摸索陌生代码库
- 合并前做漏洞、泄露密钥与风险依赖审计

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A dev workflow for Claude Code that won't call your work done until your tests, linter and build exit zero — and w
> L50: /dev-cycle   →   /dev-qa   →   /dev-security   →   /dev-rc   →   /dev-finish

## 星数曲线

```mermaid
xychart-beta
    title "ToruAI/toru-claude-agents 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `786bcbd475ac` · [字段定义](../../DATASET.md)*
