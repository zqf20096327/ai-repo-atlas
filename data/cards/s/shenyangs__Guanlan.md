# shenyangs/Guanlan

⭐ 54 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/shenyangs/Guanlan) · [官网](https://Guanlan.xin) · 个人维护 · 中文 README

**给 AI Agent 用的中文互联网搜索与信源路由 CLI**

面向 AI Agent 的中文互联网研究工具，以 CLI 形式提供：中文网页搜索、信源路由（官方/央媒/社区/垂类媒体）、网页转 Markdown 阅读、热榜与 RSS 观察、股票财经结构化入口，并输出 evidence_bundle 等可追溯证据包供 Agent 继续推理。支持本地归档快照、Research Case 可恢复任务、standing intent 监视。基础搜索无需 API 密钥或注册；当前为 Alpha 阶段，部分平台能力为 best-effort/experimental。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 信源路由：政策查官方与央媒、口碑查社区样本、技术查开发者与 RSS
- 网页转 Markdown 与公开专项抽取，带正文质量与 trace
- evidence_bundle_v1 证据包与本地不可变快照归档
- MCP 接入，支持可恢复的 Research Case 长任务

## 适用场景

- 让 Agent 检索并核对中文政策原文与官方公告
- 观察中文互联网热榜与 RSS 中的新动态
- 追踪开源项目版本发布差异与变化
- 核查网页价格、日期等事实并对比基线差异

## 场景标签

`科研工具` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  临流观势，循源取义。观澜是面向 AI Agent 的中文互联网研究工具：会路由信源、阅读网页、观察热榜、整理证据。
> L29: 观澜不是“又一个搜索 CLI”，而是给 AI Agent 用的中文互联网研究底座：它会先判断该去哪里找，再把网页、热榜、RSS、官方源、垂类媒体和社区样本整理成可追溯的证据上下文。
> L49: 8. **可恢复研究任务**：`case` 把长研究固化为本地 Research Case，支持持久化状态、暂停、恢复、取消、过期和审计；MCP `tasks` profile 同步提供 Resources/Tasks。

## 星数曲线

```mermaid
xychart-beta
    title "shenyangs/Guanlan 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-27", "2027-01-02"]
    y-axis "stars" 52 --> 58
    line [57, 53, 54, 54]
```

2026-12-03 57 → 2027-01-02 54（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `dea4c7610e0a` · [字段定义](../../DATASET.md)*
