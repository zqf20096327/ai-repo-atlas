# necoz-oss/changelog-bot

⭐ 46 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/necoz-oss/changelog-bot) · 组织维护

**给开发者的 Git 历史自动生成 changelog 的 CLI 与 GitHub Action**

读取仓库的 commit 历史、PR 标题与 release notes，生成分类的 changelog 条目，输出目的地可选 pull request、本地文件或 stdout，并可作为 GitHub Action 或可复用 workflow 在 CI 中运行。LLM 调用为可选：支持配置 provider 生成带语气润色的摘要；无 API key 时回退到基于 git log 的确定性启发式输出。另含 --check 漂移校验、dry-run 诊断、以及从 PR/issue 证据提取 WHY 注记的 best-effort 机制。项目处于 v0.x 预发布阶段，接口可能变更，建议固定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 可选：无 API key 时回退确定性启发式输出，AI 不可用不阻断发布
- 输出目的地可选 pull-request / file / stdout，CI 中可用 --check 做漂移校验
- --audience 过滤用户可见类别（Breaking/Added/Fixed/Changed）
- --why 从 PR 描述与 issue 证据提取变更原因，带置信度门控与预算限制

## 适用场景

- 发布新版本时自动生成 CHANGELOG 并开 PR
- 在 CI 中校验已提交的 changelog 是否与生成内容一致
- 无 API key 环境下用确定性模式生成发布说明

## 场景标签

 · 领域:开发者工具/CI 自动化

## 证据(README 行号)

> L14: - **LLM superpowers (optional):** Connect OpenAI or Anthropic for tone-aware summaries or skip API keys entirely an
> L166: If the selected provider API key is not set, the CLI skips model calls and builds a heuristic section from git log

## 星数曲线

```mermaid
xychart-beta
    title "necoz-oss/changelog-bot 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 31 --> 47
    line [32, 33, 34, 35, 37, 38, 39, 40, 42, 43, 44, 45, 46]
```

2026-11-02 32 → 2026-12-07 46（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c377ba22c1cc` · [字段定义](../../DATASET.md)*
