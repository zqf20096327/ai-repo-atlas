# calderbuild/VibeDoc

⭐ 380 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/calderbuild/VibeDoc) · [官网](https://vibedoc-seven.vercel.app) · 个人维护 · 中文 README

**给开发者：把代码/想法转成架构图、缺口审计与 agent 规格包**

一个双向架构工作室：Backend Lens 将粘贴或上传的后端代码（FastAPI/Flask/Django/Express 等）在 1 秒内生成 Mermaid 架构图、请求鉴权时序图与 7 项确定性缺口检查（鉴权缺失、输入未校验、硬编码密钥等），输出健康分与修复 prompt；Spec Studio 将产品想法编译为 SPEC.md/AGENTS.md/TASKS.md 等 agent 可直接消费的规格包。核心分析零 API key 本地运行，可选接入多家 LLM 做语义审查；提供 FastAPI Web Studio、CLI CI 门禁与零依赖 stdio MCP server 三种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 项确定性缺口检查（<1s，零 API key），含 file:line 定位与 0-100 健康分
- 想法→SPEC.md/AGENTS.md/TASKS.md 的 agent-ready 规格包编译
- CLI 子命令支持 --fail-on 阈值退出码，可用于 GitHub Actions
- 零依赖 stdlib JSON-RPC MCP server，暴露 3 个分析工具

## 适用场景

- CI 流水线里对后端仓库做安全与健壮性缺口门禁
- 把一行想法快速变成编码 agent 可执行的规格与任务切片
- 梳理现有后端路由的架构图与鉴权旁路问题

## 场景标签

`代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Map existing backend code into architecture diagrams and gap audits in under 1 second, or compile a product idea i
> L19: VibeDoc v2.0 closes both sides of that loop inside one zero-build FastAPI Web Studio, a CLI CI gate, and a zero-dep
> L59: - **stdio MCP server (`python -m vibedoc mcp`)**: Pure standard-library JSON-RPC 2.0 server exposing `analyze_backe

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/VibeDoc 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 374 --> 381
    line [375, 376, 377, 378, 380, 380]
```

2026-12-16 375 → 2027-01-02 380（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `13a4e4febe5c` · [字段定义](../../DATASET.md)*
