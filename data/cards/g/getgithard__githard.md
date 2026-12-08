# getgithard/githard

⭐ 3 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/getgithard/githard) · [官网](https://githard.dev) · 组织维护

**为开源新维护者提供 GitHub 仓库搭建与运营的 Claude Code 插件**

一个 Claude Code 插件，为缺少维护者经验的新手将 GitHub 组织与仓库搭建到位并辅助日常运营：issue 拆分、fork PR 安全审查、仅在检查通过时执行的合并脚本、带校验和与构建证明的发布流程、OpenSSF 徽章提升等。由 15 个技能组成，每个技能带有无插件对照的评估；另提供 org-audit.sh 审计脚本与 docs.githard.dev 文档。安装方式为 Claude Code 的 plugin marketplace 命令，发布物附 sigstore 证明与可复现构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个技能覆盖仓库搭建、贡献者管理、发布、安全与写作
- 合并脚本仅在 CI 与 DCO 检查全绿后执行合并
- 发布附校验和、build attestation 与可复现构建验证
- 每个技能带有带/不带插件两种运行的评估

## 适用场景

- 从零搭建组织与仓库的规范配置
- 安全地接收陌生人的贡献与 fork PR
- 生成带证明的可验证发布

## 场景标签

 · 领域:开发者工具/开源项目治理

## 证据(README 行号)

> L6: Boot camp for your GitHub repos.
> L45: Fifteen skills, each with evals that run with and without the plugin:
> L57: In Claude Code:

## 星数曲线

```mermaid
xychart-beta
    title "getgithard/githard 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1e4c50021bd9` · [字段定义](../../DATASET.md)*
