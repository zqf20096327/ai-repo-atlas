# modfin/bellman

⭐ 71 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/modfin/bellman) · 组织维护

**Golang 库与代理服务：统一接口调用多家 LLM 供应商**

Bellman 由两部分组成：Go 库直接对接各 LLM 供应商，bellmand 服务通过 HTTP API 以单一 API key 代理所有供应商请求。支持对话、结构化输出、工具调用、二进制输入（图像/PDF）、嵌入模型与决策模型（概率型分类/路由），并提供 reasoning level 控制、provider 特定配置与 agent 辅助库。定位是降低在不同模型/供应商之间切换的成本，属于模型接入层，不产出面向终端用户的 AI 内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Go 库与 bellmand 代理服务双层架构，单一 API key 接入多家供应商
- 支持 VertexAI/Gemini、OpenAI、Anthropic、VoyageAI、Ollama、vLLM、TypeSafe
- 覆盖对话、结构化输出、工具、图像/PDF 输入、嵌入与决策模型
- 统一 reasoning level 接口，各供应商自行映射到对应设置

## 适用场景

- Go 项目中在多家 LLM 供应商之间切换而不改业务代码
- 用 bellmand 代理统一管理团队的多供应商 API key 与用量标签
- 为分类/路由/打分场景调用概率型决策模型
- 调用嵌入模型构建检索或向量化流程

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: It tries to be a unified interface to interact with LLMs and embedding models.
> L10: Bellman consists of two parts. The library and the service.
> L11: The go library enables you to interact with the different LLM vendors directly while the service,

## 星数曲线

```mermaid
xychart-beta
    title "modfin/bellman 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-11-22 71 → 2026-12-21 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8a9a820d150f` · [字段定义](../../DATASET.md)*
