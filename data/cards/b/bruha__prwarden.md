# bruha/prwarden

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/bruha/prwarden) · 个人维护

**自托管 PR 审查工具：AI 引擎审查、第二个模型复核后回帖**

基于 GitHub CLI 的自托管 pull request 审查器，支持可插拔的 AI CLI 引擎。运行流程：列出开放 PR、在临时 worktree 中检出 PR 的确切 head、以最多三个层级（方案设计/文档/代码）调用 AI CLI 审查，每个候选发现交由第二个模型（验证器）试图反驳，控制器用代码校验引用行；仅存活的发现以行内评论回帖，完整且无发现时可批准。机制上限制：模型只提建议，资格、验证、去重与交付均为固定代码；交付默认关闭，需配置门与 --live 标志同时生效；本地 JSON 状态文件防止重复回帖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 PR 精确 head 的 worktree 审查，最多三级（设计/文档/代码）
- 每个发现由第二模型复核并校验引用行后才交付
- Kiro/Claude Code/Codex/Antigravity 可互换并互相兜底，也支持自定义命令
- doctor --canary 检查引擎是否越出审查工作区

## 适用场景

- 定时扫描组织仓库的开放 PR 并自动回帖审查意见
- 对自己账号发起的 PR 将审查结果路由到 Slack
- 为分支保护规则提供来自专用审查账号的批准

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted pull-request reviewer with pluggable AI CLI engines. It discovers
> L33: and delivery are plain code, the same for every engine. Kiro, Claude Code, Codex,
> L220: - An authenticated supported review CLI: Antigravity, Codex, Claude Code, Kiro,

## 星数曲线

```mermaid
xychart-beta
    title "bruha/prwarden 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-30 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bbe2fc87169e` · [字段定义](../../DATASET.md)*
