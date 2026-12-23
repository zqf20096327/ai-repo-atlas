# jagmarques/asqav-compliance

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/jagmarques/asqav-compliance) · [官网](https://asqav.com) · 个人维护

**扫描 AI agent 代码治理缺口的 CI/CD 合规 GitHub Action**

以 GitHub Action 形式在每次 PR 上静态扫描导入 AI agent 框架的 Python 文件，检查审计日志、策略执行、撤销机制、人工监督、错误处理五类治理缺口，输出 0-100 合规分与 Markdown 报告，并映射到 EU AI Act 第 14/15 条、DORA 与 ISO 42001 要求。扫描完全在仓库 CI runner 内运行，通过静态模式匹配完成，不向外部传输代码。支持 fail-on-gaps 阻断 PR，配套提供运行时治理 SDK。许可证为 Elastic License 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个治理类别的静态扫描与 0-100 合规评分
- 映射 EU AI Act、DORA、ISO 42001 条款要求
- 开箱识别 12 个 AI agent 框架的用法
- fail-on-gaps 输入可阻断不合规 PR

## 适用场景

- 在每次 PR 上自动检查 AI agent 代码的治理缺口
- 按 EU AI Act / DORA / ISO 42001 条款做合规对照
- 在 CI 中与其他检查组成矩阵并阻断不合规合并

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: **CI/CD compliance scanner for AI agents.** Catches governance gaps in your AI agent code on every pull request - a
> L36: This GitHub Action runs entirely inside your repository's CI runner. It reads the changed files in the pull request
> L122: Works out of the box with 12 AI agent frameworks:

## 星数曲线

```mermaid
xychart-beta
    title "jagmarques/asqav-compliance 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `206a67acf0dc` · [字段定义](../../DATASET.md)*
