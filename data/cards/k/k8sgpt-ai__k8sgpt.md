# k8sgpt-ai/k8sgpt

⭐ 8,414 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/k8sgpt-ai/k8sgpt) · [官网](http://k8sgpt.ai) · 组织维护

**扫描 Kubernetes 集群并用 LLM 解释诊断结果的 CLI/SRE 工具**

k8sgpt 是一个扫描 Kubernetes 集群、诊断并分诊问题的 CLI 工具，内置一组分析器（pod、deployment、ingress、PVC 等 30 余种），以英文输出最相关的信息并可选择调用 LLM 后端生成解释（--explain）与官方文档引用（--with-doc）。支持 OpenAI、Azure、Cohere、Amazon Bedrock、Gemini 及本地模型等后端，默认后端为 OpenAI。可通过 k8sgpt-operator 部署进集群做持续监控，集成 Prometheus/Alertmanager，并内置 MCP 服务器供 Claude Desktop 等客户端调用。发送 AI 后端前可对敏感数据匿名化。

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

- 内置 30 余种 Kubernetes 分析器，支持自定义分析器
- 可选 LLM 后端解释分析结果，默认 OpenAI，含 Bedrock/Gemini/Cohere/本地模型
- 分析期间对敏感数据（对象名、标签等）匿名化，返回后再还原
- 内置 MCP 服务器（默认端口 8089），可与 Claude Desktop 集成

## 适用场景

- 扫描集群找出异常负载并生成英文诊断
- 运维值班时对集群问题做持续监控与告警集成
- 通过 Claude Desktop 对话式查询集群健康状况

## 场景标签

 · 领域:DevOps/Kubernetes 运维

## 证据(README 行号)

> L15: `k8sgpt` is a tool for scanning your Kubernetes clusters, diagnosing, and triaging issues in simple English.
> L17: It has SRE experience codified into its analyzers and helps to pull out the most relevant information to enrich it 
> L402: K8sGPT uses the chosen LLM, generative AI provider when you want to explain the analysis results using --explain f

## 星数曲线

```mermaid
xychart-beta
    title "k8sgpt-ai/k8sgpt 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 8355 --> 8419
    line [8360, 8361, 8364, 8366, 8371, 8372, 8381, 8380, 8381, 8382, 8385, 8390, 8392, 8396, 8401, 8402, 8404, 8406, 8407, 8408, 8409, 8411, 8412, 8414]
```

2026-12-01 8,360 → 2026-12-30 8,414（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9fabcd9c181a` · [字段定义](../../DATASET.md)*
