# smarter-sh/smarter

⭐ 18 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/smarter-sh/smarter) · [官网](https://smarter.sh/) · 组织维护

**企业自托管 AI 平台：代理网关+YAML 声明式管理 LLM 应用**

自托管的开源 AI 平台，以 Smarter Proxy 为统一检查点：将 OpenAI、Anthropic、Gemini 等提供商 API 收拢到单一 base URL，应用只改 URL 与 key 即接入；平台侧提供预算限额、输入输出护栏、审计日志与成本核算。应用通过 YAML 清单（SAM）声明式定义，无代码部署，支持 API/SQL/Web 搜索/文档等 Resource 与 MCP 客户端；Orchestrator 可编排多 LLMClient 的多 agent 工作流。基于 Django/DRF/Pydantic，本地用 Docker Compose 运行，生产可上 Kubernetes（Helm chart），并附 23 门教学课程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Smarter Proxy 统一接入多家提供商 API，含预算、护栏与审计
- YAML 声明式清单定义 AI 应用，无需编写代码即可部署
- 多 agent 编排（Orchestrator）与 MCP 客户端、向量库支持
- 提供 Python SDK、NPM 包、React 聊天组件与 VS Code 扩展

## 适用场景

- 企业将分散的 AI 调用收拢到统一网关做预算与审计管控
- 业务分析师用 YAML 清单搭建内部 AI 应用
- 在自有基础设施上部署多 agent 工作流并按账户共享资源
- 高校/企业用内置课程开展 AI 教学

## 场景标签

`多智能体` `工作流自动化` `教程课程` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: Smarter is a free, open source platform that you run on your own
> L21: it puts OpenAI, Anthropic, Google Gemini and other providers behind one
> L102: - **No code. Just a manifest.** A Smarter Manifest (SAM)

## 星数曲线

```mermaid
xychart-beta
    title "smarter-sh/smarter 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-05", "2026-12-09", "2026-12-21"]
    y-axis "stars" 15 --> 19
    line [17, 16, 17, 18, 18]
```

2026-11-22 17 → 2026-12-21 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6afd38843799` · [字段定义](../../DATASET.md)*
