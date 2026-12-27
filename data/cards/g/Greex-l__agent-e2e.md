# Greex-l/agent-e2e

⭐ 7 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Greex-l/agent-e2e) · [官网](https://github.com/Greex-l/agent-e2e) · 个人维护 · 中文 README

**给测试团队用 agent 生成、修复并维护 Playwright E2E 用例的框架**

Agent 驱动的 E2E 测试框架：将验收标准加浏览器探索结果转成 Python/YAML 成对用例，在 pytest 中确定性运行并记录操作证据。修复流程只允许改动 locator（AST 白名单守卫），并用故意出错的对照版校验候选补丁；维护流程分片跑波次、要求连续干净波次才给出验证结论。知识检索用 BM25/TF-IDF-SVD/RRF，可选拼接嵌入索引。默认全流程无需模型 key，模型生成端点通过环境变量选配。报告为离线 HTML，支持中英切换，可对接 Jenkins 聚合只计数摘要。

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

- Python/YAML 成对用例由 AST 与 YAML 契约校验
- 守卫式 locator 修复：仅允许字面 locator 编辑，附负向对照校验
- 业务断言不可削弱、非绿结果不得变绿的硬保证
- 离线探索 agent 与混合检索演示均可无模型 key 运行

## 适用场景

- 从验收标准批量生成可维护的 Playwright 测试用例
- UI 变更后自动修复失效 locator 而不改断言
- 分片维护大规模用例集并输出审查队列
- 在 Jenkins 中聚合多任务只计数报告

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Agent-driven E2E testing framework for authoring, repairing and unattended maintenance.**
> L46: - **Knowledge index (RAG)**: cited notes retrieved with BM25, TF-IDF/SVD and RRF,
> L69: The browser runner does not call a model during normal execution. A generation

## 星数曲线

```mermaid
xychart-beta
    title "Greex-l/agent-e2e 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-26 7 → 2026-12-27 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6f865f61ca49` · [字段定义](../../DATASET.md)*
