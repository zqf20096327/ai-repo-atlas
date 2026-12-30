# zaynstackdev/codebilli-action

⭐ 9 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/zaynstackdev/codebilli-action) · [官网](https://codebilli.com) · 组织维护

**GitHub PR 的 AI 代码审查 Action：自带模型密钥，问题二次核验后评论**

以 GitHub Action 形式在用户自己的 runner 上运行的 AI 代码审查工具：读取 PR diff（只读不执行），脱敏密码后发送到用户自选的模型 provider，第一遍用 PR-Agent 或 Open Code Review 找问题，第二遍逐条尝试推翻，并通过纯代码检查引文行真实存在，未通过的评论不发布，每次最多发五条评论并附一条摘要。仅支持 GitHub，不支持 GitLab/Bitbucket；免费模型在私有仓库被拒用；作者自述为 1.0.0 新版本，漏检率较高，定位为第二双眼睛。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双重核验机制：第二遍推翻 + 代码检查引文行存在性
- 支持约 40 家模型 provider，用户自带密钥（BYOK）
- 全部在用户 GitHub runner 上运行，无中间服务器与追踪
- max-usd 花费上限，超出即停止审查

## 适用场景

- 给 GitHub 仓库的 pull request 自动加 AI 审查评论
- 私有仓库中用自带密钥做低成本代码审查
- 作为人工审查之外的第二道检查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: **Codebilli is an open source GitHub Action that reviews pull requests with AI, using your own model key.** It runs
> L43: 3. **The first pass looks for problems,** with PR-Agent or
> L45: 4. **The second pass tries to knock each one down.** To survive, a problem needs an input that breaks and a quoted 

## 星数曲线

```mermaid
xychart-beta
    title "zaynstackdev/codebilli-action 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-26 9 → 2026-12-30 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `69aa82d85e53` · [字段定义](../../DATASET.md)*
