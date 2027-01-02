# kyonjova/hyperflare-core-catalogue

⭐ 5 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kyonjova/hyperflare-core-catalogue) · [官网](https://kyonjova.github.io/hyperflare-core-catalogue/) · 个人维护

**社区维护的 Hyperflare 编译核心目录，按 NVIDIA GPU 目标检索**

社区维护的可搜索目录，收录针对 NVIDIA GPU 目标（GB10/SM121、GB202/SM120、GB300/SM103、GA10B/SM87）编译的 Hyperflare cores。条目按上游基础模型 release 以 YAML 文件存储，衍生微调建模为 variants；提供在线站点、Web 提交表单（Issue 转 PR 工作流）、schema 校验与测试脚本，以及 llms.txt、catalogue.json 等 agent 与 API 发现入口。链接的核心与上游模型受其各自 Hugging Face 许可约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 4 个 NVIDIA GPU 目标（SM121/SM120/SM103/SM87）
- YAML 条目 + JSON schema 校验与跨文件规则验证
- llms.txt / catalogue.json / submission.schema.json 支持 agent 与 API 发现
- Web 提交表单经 GitHub Issue 自动开 PR 并由工作流校验

## 适用场景

- 查找适配自己 NVIDIA GPU 型号的已编译核心
- 按 schema 通过 PR 或表单提交新核心
- 用 catalogue.json 接入下游工具链

## 场景标签

 · 领域:LLM 基础设施/模型编译目录

## 证据(README 行号)

> L1: # Hyperflare Core Catalogue
> L3: A community-maintained, searchable catalogue of compiled Hyperflare cores across NVIDIA GPU targets (**GB10** / SM12
> L7: - **Agent & API Discovery:** `llms.txt` · `catalogue.json` · `submission.schema.json`

## 星数曲线

```mermaid
xychart-beta
    title "kyonjova/hyperflare-core-catalogue 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-21 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b48ec306aa31` · [字段定义](../../DATASET.md)*
