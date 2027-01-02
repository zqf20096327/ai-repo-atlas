# huggingface/hub-sync

⭐ 28 · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/huggingface/hub-sync) · 组织维护

**把 GitHub 仓库同步到 Hugging Face Hub 的 GitHub Action**

官方维护的 GitHub Action，通过 uvx 调用 HF CLI（hf，1.19.0+），在 push 时把仓库同步到 Hugging Face Hub 的 Spaces、Models 或 Datasets。鉴权支持 HF_TOKEN secret 与 Trusted Publishing 短期令牌两种方式；默认镜像模式会删除 Hub 上已移除的文件（可用 delete_removed: false 关闭）。内置固定排除规则（根 .git*、嵌套 .git/ 与 .github/），并提供 exclude/include 的 fnmatch 通配过滤、子目录（monorepo）支持与来源标注的提交信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Trusted Publishing 免 token，使用按 repo_type 限定的短期令牌
- 镜像同步或只增不删（delete_removed: false）两种模式
- exclude/include 规则的 fnmatch 通配过滤与固定排除项
- 无需 Python 环境配置，复用或自动下载 runner 的 Python 3.10+

## 适用场景

- push 到 GitHub 后自动把模型文件同步到 HF Hub
- 维护 GitHub 与 HF Space 的镜像
- monorepo 中只上传子目录到指定 Hub 仓库

## 场景标签

 · 领域:开发者工具/CI-CD

## 证据(README 行号)

> L3: A GitHub Action that syncs your repository to Hugging Face Hub 🤗
> L5: Uses the official HF CLI via `uvx` to deploy to Spaces, Models, or Datasets.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hub-sync 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-12-03 25 → 2027-01-02 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b3731495a445` · [字段定义](../../DATASET.md)*
