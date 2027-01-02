# PxA-Labs/AutoMaintainer

⭐ 30 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/PxA-Labs/AutoMaintainer) · [官网](https://auto-maintainer.vercel.app) · 组织维护

**在 GitHub 仓库内运行的自主 AI 软件工程 Agent 团队**

基于 LangGraph 的多 Agent 流水线，读取仓库 issue 后由 Architect/Visionary/Reviewer-PM/Implementer/Maintainer 五个 Agent 分工完成决策、单文件修改、PR 创建与代码审查；默认人工合并（MERGE_POLICY=human），支持 ci/auto 合并策略与信任门校验。引擎以 automaintainer Python 包独立运行，或由 FastAPI 服务与 Celery worker 承载，配 Supabase 存储、Next.js 仪表盘与 Web IDE。默认模型为 Groq 上的 Llama 3.3 70B，失败时回退到 8B；RAG、沙箱验证、ADK Reviewer、OTLP 导出等均为默认关闭的可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五 Agent LangGraph 流水线：issue → 单文件修改 → PR → 审查
- 人工门控合并策略与写入权限信任门（trust gate）
- Python SDK（AutoMaintainerEngine）可脱离服务端独立运行
- 沙箱化验证（Docker 后端）与 pgvector 代码检索（opt-in）

## 适用场景

- 让 Agent 自动认领仓库 issue 并生成待审 PR
- 配置 ci 合并策略实现测试通过后自动合并
- 通过仪表盘监控运行日志与合并策略管理
- 用 Python SDK 在进程内嵌入自动化维护流水线

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L12: AutoMaintainer runs a pipeline of LLM agents against a GitHub repository. The
> L17: The pipeline is a LangGraph graph. It holds all authority: run state,
> L20: workers, and on its own as the `automaintainer` Python package

## 星数曲线

```mermaid
xychart-beta
    title "PxA-Labs/AutoMaintainer 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-18", "2027-01-02"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-12-04 28 → 2027-01-02 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `1c6da5cc9493` · [字段定义](../../DATASET.md)*
