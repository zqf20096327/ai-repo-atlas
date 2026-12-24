# k8sgpt-ai/k8sgpt

⭐ 8,409 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/k8sgpt-ai/k8sgpt) · [官网](http://k8sgpt.ai) · 组织维护

**扫描 Kubernetes 集群并用 LLM 解释故障的 CLI/SRE 工具**

k8sgpt 是扫描 Kubernetes 集群、诊断与分诊问题的 CLI 工具，内置 14 个默认分析器与 20 余个可选分析器（Pod、Deployment、Ingress、NetworkPolicy、Karpenter NodeClaim 等），提取与问题相关的信息后交给所选 LLM 后端生成解释（--explain），并可附带官方文档（--with-doc）。支持 OpenAI、Azure、Cohere、Amazon Bedrock、Gemini 及本地模型等后端，发送前可对敏感数据匿名化。提供 brew/rpm/deb/apk 安装、Windows 二进制、Helm Chart 与 k8sgpt-operator 集群内部署，支持 gRPC serve 模式与 MCP 服务器（默认端口 8089），可接入 Claude Desktop 等客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个默认启用、20 余个可选的内置集群分析器
- 多 LLM 后端（OpenAI/Azure/Cohere/Bedrock/Gemini/本地模型），默认 OpenAI
- 发送 AI 前对 Kubernetes 对象名等敏感数据匿名化
- MCP 服务器模式可被 Claude Desktop 等 MCP 客户端调用

## 适用场景

- 扫描集群并让 AI 用英文解释 Pod/Service 等异常原因
- 在集群内通过 operator 做持续监控并对接 Prometheus/Alertmanager
- 通过 Claude Desktop 对话式查询集群健康状态与修复建议
- 解释结果前匿名化对象名以保护敏感数据

## 场景标签

 · 领域:DevOps/Kubernetes 运维

## 证据(README 行号)

> L15: `k8sgpt` is a tool for scanning your Kubernetes clusters, diagnosing, and triaging issues in simple English.
> L19: _Out of the box integration with OpenAI, Azure, Cohere, Amazon Bedrock, Google Gemini and local models._
> L402: K8sGPT uses the chosen LLM, generative AI provider when you want to explain the analysis results using --explain f

## 星数曲线

```mermaid
xychart-beta
    title "k8sgpt-ai/k8sgpt 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8342 --> 8414
    line [8348, 8355, 8357, 8358, 8357, 8360, 8361, 8364, 8366, 8371, 8372, 8381, 8380, 8381, 8382, 8385, 8390, 8392, 8396, 8401, 8402, 8404, 8406, 8407, 8408]
```

2026-11-25 8,348 → 2026-12-24 8,408（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b6daabb09175` · [字段定义](../../DATASET.md)*
