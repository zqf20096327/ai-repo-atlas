# entireio/cli

⭐ 5,400 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/entireio/cli) · [官网](https://entire.io) · 组织维护

**把 AI agent 会话捕获进 Git 工作流的 CLI 工具**

Entire CLI 是 Entire（一个面向 agent 与人类协作的 Git 托管平台）的终端客户端：通过 git hooks 捕获各 agent 会话生成 checkpoint（含 prompt、transcript、改动文件），以独立 Git refs 存储并与 commit 关联；支持在 Entire 服务器或 GitHub 镜像上托管仓库、多区域副本，提供 Trails 变更评审（agent 评分的 evals）、混合检索（entire search）与 API 访问。通过插件机制扩展，MIT 许可，macOS/Linux/Windows 可安装。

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

- 通过 git hooks 捕获 agent 会话，checkpoint 以 Entire-Checkpoint trailer 关联 commit
- entire search 对 checkpoints、commits、sessions 做语义+关键词混合检索
- Trails 提供每次 push 由 review agent（risk/security/drift 等预设）评分的 findings
- 支持 GitHub 镜像并保留原 GitHub 权限、分支保护与 CI（GitHub Actions/Buildkite/Depot）

## 适用场景

- 在团队仓库中保留每个 commit 背后的 agent 会话记录以便回溯
- 用检索查到某段代码是怎么被 agent 写出来的
- 在合并前用 agent 评审对每次 push 做安全与风险评估

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Entire is a Git forge built for agent–human collaboration. This CLI is how you and your agents use Entire from the t
> L9: - **Continuous memory** — capture every agent session as a checkpoint linked to your commits; entire-brain combines 
> L103: `entire enable` connects your agents and installs Entire's git hooks, keeping any hooks you already have. Use your

## 星数曲线

```mermaid
xychart-beta
    title "entireio/cli 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5326 --> 5406
    line [5332, 5333, 5334, 5337, 5341, 5342, 5344, 5349, 5353, 5354, 5351, 5352, 5354, 5357, 5362, 5363, 5368, 5373, 5377, 5380, 5384, 5383, 5390, 5394, 5400, 5400]
```

2026-11-12 5,332 → 2026-12-11 5,400（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `36b20735f752` · [字段定义](../../DATASET.md)*
