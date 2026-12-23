# bts-io/codehawk

⭐ 107 · TypeScript · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/bts-io/codehawk) · [官网](https://codehawk.app) · 组织维护

**在自家 GitHub Actions 中运行的 AI PR 审查与安全扫描工具**

以 GitHub 复用工作流形式嵌入仓库 CI：提供静态/依赖扫描（Semgrep、Gitleaks、zizmor、OSV-Scanner，无模型调用）、基于变更行的 AI PR 审查与回复问答、为带标签 issue 生成带验证测试的草稿修复 PR、容器内浏览器流程录制与诊断，以及由第二个模型交叉确认的每周轮换审计。通过 GitHub App 以受限权限回帖；用户自带模型 key，可设 fallback 与花费上限。GPL-3.0-or-later 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PR 静态扫描（Semgrep CE/Gitleaks/zizmor/OSV-Scanner）不调用模型
- AI 审查附带 summary 持续更新与逐条回复能力
- 草稿修复 PR 附带修复前失败、修复后通过的测试
- 每条周审发现由第二个不同模型确认后才提交

## 适用场景

- 在自托管 CI 中对 PR 做 AI 代码审查与安全扫描
- 让 AI 为 issue 生成带验证测试的草稿修复
- 对 Web 应用做容器化浏览器流程检查并出诊断

## 场景标签

`代码审查` `网络安全` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Pull request reviews, security scans, verified fixes and browser checks for GitHub, run in your own Actions with yo
> L14: Code Hawk runs as reusable workflows in your repository's GitHub Actions. Each job does one thing, and the GitHub A
> L74: 2. Choose a provider and model there, or edit `.github/codehawk.json` in the **Set up Code Hawk** pull request. Eac

## 星数曲线

```mermaid
xychart-beta
    title "bts-io/codehawk 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 22 --> 115
    line [29, 61, 83, 94, 101, 98, 100, 107, 108, 107, 107]
```

2026-12-06 29 → 2026-12-23 107（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fec0d62a2fd1` · [字段定义](../../DATASET.md)*
