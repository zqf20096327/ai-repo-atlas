# okfcli/okf

⭐ 36 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/okfcli/okf) · [官网](https://useokf.com) · 个人维护

**面向 AI Agent 的 OKF 知识目录 CLI：创建、校验、检索与图分析**

okf 是 Open Knowledge Format（OKF）的 Go 实现命令行工具，覆盖 bundle 的创建、规范校验、lint、索引生成、标签/文本搜索、反链与图结构检查。为使 AI Agent 无需读文档即可驱动，提供三机制：`okf schema` 输出机器可读的完整 CLI 元数据、默认 JSON 输出、结构化错误信封与稳定退出码。单静态二进制、无运行时依赖，validate 支持 SARIF 2.1.0 供 GitHub 代码扫描接入。项目处于早期开发，`serve`/`render`/`okf-go` 库尚在计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- `okf schema` 输出每条命令的机器可读元数据，供 Agent 一次调用掌握全部 CLI 表面
- 所有命令默认输出 JSON，错误以结构化信封与稳定退出码返回
- validate 支持 SARIF 2.1.0 输出，可直接被 GitHub Code Scanning 摄取
- 实现 OKF v0.2 的溯源、信任层级、生命周期与证明计算等一等特性

## 适用场景

- 让 AI Agent 自主编写并校验数据目录概念文档的流水线
- 迁移或收购后对大型 OKF bundle 做健康度审计
- 在 CI 中以 `okf validate` 作为 PR 质量门禁
- 新成员由 Agent 引导浏览团队知识图谱

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L9: Google's reference OKF implementation is Python + Gemini + BigQuery - vendor-locked to Google's cloud. `okf` is the 
> L11: **Agentic-first** means an AI agent can discover, understand, and drive the entire CLI without reading documentatio

## 星数曲线

```mermaid
xychart-beta
    title "okfcli/okf 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 29 --> 37
    line [31, 30, 31, 33, 34, 36, 36]
```

2026-11-18 31 → 2026-12-17 36（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0da07a872486` · [字段定义](../../DATASET.md)*
