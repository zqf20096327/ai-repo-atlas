# visto-ai/visto-ai

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/visto-ai/visto-ai) · [官网](https://visto-ai.com) · 组织维护

**自托管 AI PR 审查服务：找出缺陷并标注哪些改动需人工复核**

以 GitHub App 形式部署的自托管代码审查服务，审查每个 pull request 并回答两个问题：改动有什么缺陷（必须附带具体失败场景的可证实发现），以及哪些改动块需要人工判断（每块给出 0-100% 需人评分，超阈值列入清单）。以普通 GitHub review 形式回帖，支持每次 push 增量审查、/review 命令、可选自动批准与合并门禁、回放与回测评估。部署为一个容器加 Postgres，模型端点由用户自配，支持 dry run 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个改动块输出 0-100% 人工复核评分，默认阈值 70%
- blocker/major 级发现必须描述具体失败场景，不做风格性意见
- 支持回放与回测：在已合并 PR 上无副作用地评估审查效果
- 可选自动批准、合并门禁、内联注释与基于检索的学习机制

## 适用场景

- 自托管审查团队 GitHub 仓库的全部 pull request
- 让审查者只读高风险改动，低风险 PR 自动合并
- 上线前用已合并的 PR 回测审查质量

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: Visto AI reviews every pull request on your GitHub repositories and answers two questions:
> L25: Reviewers read only what is risky. Low-risk pull requests can be approved automatically and merge without waiting. 
> L64: - **Self-hosted.** One container plus Postgres. Your code leaves your server only for the model endpoints, MCP serv

## 星数曲线

```mermaid
xychart-beta
    title "visto-ai/visto-ai 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10"]
    y-axis "stars" 2 --> 12
    line [3, 10, 11, 11]
```

2026-11-30 3 → 2026-12-10 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `13b009724cc8` · [字段定义](../../DATASET.md)*
