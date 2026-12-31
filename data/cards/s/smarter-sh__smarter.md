# smarter-sh/smarter

⭐ 18 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/smarter-sh/smarter) · [官网](https://smarter.sh/) · 组织维护

**企业自托管 AI 平台：代理、清单化部署与治理 LLM 应用**

开源自托管平台，核心是 Smarter Proxy：将 OpenAI、Anthropic、Google Gemini 等提供商统一到一个检查点，提供预算控制、提示与回答的护栏检查、审计记录，应用只需改 base URL 和 API key 即可接入。应用通过 YAML 声明式清单（SAM）描述并以 smarter apply 部署，支持 API/SQL/Web 搜索/MCP/向量存储等资源类型，由 Orchestrator 编排多 agent 工作流。基于 Django/DRF/Pydantic 构建，可单容器运行或经 Helm 部署到 Kubernetes，附带 24 门教学课程与 Python SDK、NPM 包、VS Code 扩展。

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

- Smarter Proxy 统一多家模型提供商，含预算、护栏与审计
- YAML 声明式清单部署 AI 应用，无需编写代码
- LLMClient/Orchestrator 组合插件与多 agent 工作流
- 输入/输出护栏覆盖提示注入、越狱、敏感数据等检查

## 适用场景

- 在企业自有基础设施上统一管控多家 LLM 的访问与支出
- 业务人员用 YAML 清单搭建和变更 AI 应用
- 通过 Kubernetes Helm chart 扩展到生产部署

## 场景标签

`多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: Smarter is a free, open source platform that you run on your own
> L21: it puts OpenAI, Anthropic, Google Gemini and other providers behind one
> L147:  - Build every AI resource with declarative YAML manifests, with no Python

## 星数曲线

```mermaid
xychart-beta
    title "smarter-sh/smarter 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-31"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-02 16 → 2026-12-31 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6df625cf58ca` · [字段定义](../../DATASET.md)*
