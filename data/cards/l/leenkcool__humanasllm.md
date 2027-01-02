# leenkcool/humanasllm

⭐ 30 · JavaScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/leenkcool/humanasllm) · [官网](https://humanasllm.anytd.com/landing/) · 个人维护 · 中文 README

**OpenAI 兼容网关：把人工工程师作为 human-llm 路由接入 Agent**

以网关形态提供「人即模型」路由：对外暴露 OpenAI 兼容 /v1/chat/completions（含 SSE 流式）与 /v1/approvals 审批接口，Agent 调度池新增 human-llm 模型即可零代码接入，把涉密/需人工判断的任务派发给工程师，完成后按大模型格式返回。内置分级策略引擎（涉密类禁 AI 兜底）、审批异步化、审计哈希链、多租户隔离、工程师评级与答复标注回流（SFT/评测 JSONL 导出）。Node.js 项目，npm 安装，依赖 PostgreSQL，支持 Windows/Linux 私有化自托管。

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

- OpenAI 兼容 /v1/chat/completions + /v1/approvals，任务异步受理，支持轮询/回调/SSE 三种取回
- tools/function calling：请求声明 tools，人工执行后回填 tool_calls
- 治理层：分级白名单锁死涉密任务、审计哈希链、合规报告、三权分立 RBAC
- 为 13 种 AI Agent 工具一键生成 SKILL/AGENT/规则配置

## 适用场景

- 涉密/私有数据任务不走 AI，经 human-llm 路由派发给工程师并留痕
- Agent 框架里把人工接入调度池，与 AI 模型混编调度
- 企业内部让 Agent 发起资源/权限申请，由人工审批
- 人工答复标注回流，沉淀私有评测集与 SFT 数据

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 让工程师作为「人肉大模型」接入多模型 Agent 调度框架。对外完全兼容 **OpenAI 标准接口**（`/v1`），调度池新增一条 `human-llm` 模型路由即可接入，**零代码改动**。涉密/私有/需人工判断的任务经此路
> L46: |**Model Routing / LLM Gateway**|coai / ClawRouter / semantic-router|Human as LLM 即网关：路由目标可以是「人」；分级引擎 = 治理版语义路由|
> L63: - **私有模型接入**：AI 中继可接任意 OpenAI 兼容模型（含私有/本地/开源模型）

## 星数曲线

```mermaid
xychart-beta
    title "leenkcool/humanasllm 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-28", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-04 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b33cf8498192` · [字段定义](../../DATASET.md)*
