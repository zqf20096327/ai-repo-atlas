# srcgrp/yolont

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/srcgrp/yolont) · [官网](https://srcgrp.dev/yolont) · 组织维护

**LLM PR 审查工具：按团队规范评分 0-100 并记忆纠正**

面向 GitHub 与 GitLab 的 LLM 代码审查 CLI：先经 gitleaks 扫描 diff，未发现密钥才送 LLM；审查从仓库草拟团队规范、标记高危区域（中间件、迁移等），按加权类别计算 0-100 分，发现项以行内评论发布，评分默认仅提示不阻断合并（可开启门禁）。用户的否决与纠正写入按作者/项目维度的记忆，`yolont distill` 可将其沉淀为持久经验。另提供本地面板与 MCP 服务器（在编码代理内做提交前检查，自身不调用 LLM）。需 Node 22.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0-100 评分由发现项按权重重算，按变更规模缩放
- 纠正写入按作者/项目的记忆，可通过 git 仓库分享给团队
- gitleaks 前置扫描，无密钥才发送 LLM 请求，失败即关闭
- MCP 服务器在编码代理内提供规范与 PR 前检查清单

## 适用场景

- 在 GitHub Actions / GitLab CI 中对每个 PR 自动发布评分与发现项
- 为标记的高危代码区域（如支付、迁移）执行额外检查
- 通过纠正记忆让审查规则随团队反馈积累
- 在 Claude Code/Cursor 内编码阶段获得规范提醒

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **PR reviews that look twice.** An LLM reviewer for GitHub and GitLab that knows *your* team's
> L124: The review catches mistakes after you push. **`yolont mcp`** stops them while you code: an MCP
> L167: **GitHub Actions**: add an `ANTHROPIC_API_KEY` secret, then

## 星数曲线

```mermaid
xychart-beta
    title "srcgrp/yolont 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0a06018c2de4` · [字段定义](../../DATASET.md)*
