# abdulmunimjemal/quellbot

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/abdulmunimjemal/quellbot) · [官网](https://quellbot.dev) · 个人维护

**自托管 GitHub AI 队友：审查 PR、解释 CI 失败、把 issue 变成 PR**

一个可自托管的 GitHub App：对每个 pull request 给出内联审查意见与可提交建议、为失败的 GitHub Actions 运行生成归因评论、将 `quell:` 标题的 issue 转成计划与 PR，并支持评论中 @提及 回复、发布说明草稿与 issue 打标。控制面为 Node 服务加 Postgres，每次模型运行在一次性 Fly Machine 或 Docker 容器中执行，使用用户自己的 Claude/ChatGPT 订阅或 API key 驱动 Claude Code 与 Codex CLI。设计上永不合并、runner 持只读令牌、推送前经确定性策略门。基于 AGPL-3.0，尚未到 1.0 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PR 内联审查、CI 失败归因、issue 转 PR、提及回复、发布说明与打标六类功能
- 自托管模式：控制面在自己的 Fly.io/Docker，模型走用户自己的订阅或 API key
- 安全机制：永不合并、只读 runner 令牌、确定性策略门、围栏提示对抗注入
- 提供 AACR-Bench v1 审查基准数据与 PR-Agent/CodeRabbit 等对比文档

## 适用场景

- 团队自托管一个自动审查每个 PR 的机器人
- CI 失败时自动得到原因解释与下一步建议
- 把 issue 自动转成计划与 pull request
- 在数据与密钥不出自有服务器的约束下使用代码审查 AI

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An open-source AI teammate for GitHub. It reviews every pull request, explains failed CI and turns issues into pul
> L60:  It uses your own [Claude subscription, ChatGPT subscription, or Anthropic or
> L62:  Codex CLIs. The control plane never runs a model itself.

## 星数曲线

```mermaid
xychart-beta
    title "abdulmunimjemal/quellbot 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `71584c780d8d` · [字段定义](../../DATASET.md)*
