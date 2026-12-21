# xsoway/auto-api-test-harness

⭐ 19 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/xsoway/auto-api-test-harness) · [官网](https://xsoway.github.io/auto-api-test-harness/) · 个人维护 · 中文 README

**给 API 测试团队把接口契约与回归失败转成可执行用例与诊断**

基于 Python + pytest + YAML 的 Agent 导向 API 测试与用例演进框架：从 OpenAPI/HAR 导入契约生成用例骨架，执行单接口与多步骤场景并产出含请求/响应/断言证据的回执；失败经规则与指纹治理分类，Agent Loop 从失败生成候选用例、评分去重后写回 evolution.yaml 形成持续演进。LLMOFF=1 时模型层用 mock 完全离线运行，模型仅参与规划、候选生成、语义诊断与报告分析等增强步骤；通过 uv 安装，配套 ah CLI、SQLite 追踪与本地 HTML 报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent Loop：失败→候选生成→评分去重→写回演进，含撤销命令
- OpenAPI/HAR 契约导入、覆盖率缺口扫描与跨接口依赖发现
- LLMOFF=1 全离线运行，敏感配置仅经环境变量注入
- 回执区分 failed/blocked/skipped/unverified，报告零外部 CDN

## 适用场景

- 接口频繁变更时自动补充和演进测试用例
- 回归失败时收集断言/状态/异常信号做根因诊断
- 从自然语言生成 YAML 测试用例草稿
- 多步骤依赖场景的严格阻塞与上下文隔离执行

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: HTTP requests, variable passing and business assertions are executed by the Harness. Models can participate in **pl
> L227: |`LLMOFF=1`|Disable all model calls; use canned/mock; zero network|
> L253: No. Plain regressions run with `LLMOFF=1`; models only participate in enhanced steps such as planning, candidate g

## 星数曲线

```mermaid
xychart-beta
    title "xsoway/auto-api-test-harness 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 20
    line [3, 4, 5, 7, 8, 10, 12, 14, 15, 16, 18, 19, 19]
```

2026-11-22 3 → 2026-12-21 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3db77db204ff` · [字段定义](../../DATASET.md)*
