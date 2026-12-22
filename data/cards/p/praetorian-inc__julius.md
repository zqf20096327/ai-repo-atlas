# praetorian-inc/julius

⭐ 259 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/praetorian-inc/julius) · [官网](https://www.praetorian.com/blog/introducing-julius-open-source-llm-service-fingerprinting/) · 组织维护

**给安全人员识别网络端点上运行的是哪种 LLM 服务的指纹工具**

Go 编写的 LLM 服务指纹识别 CLI：向目标端点发送针对性 HTTP 探测，按响应签名匹配，判定其运行的是 Ollama、vLLM、LiteLLM 等 65 种 AI 服务软件中的哪一种，并可提取端点上可用的模型列表。结果按特异性 1-100 打分排序，支持单目标/文件/stdin 输入与 table/JSON/JSONL 输出，探测规则以 YAML 文件形式可扩展，全部探测编译进单一二进制、离线运行。面向渗透测试、攻击面发现与安全评估场景，仅发送标准 HTTP 请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别 65 种 LLM 服务，覆盖自托管、网关、MCP、RAG/编排与云托管五类
- 从已识别端点提取可用模型列表，并标注 auth_required 等状态
- 特异性 1-100 打分，优先匹配最具体的服务名
- YAML 探测文件可扩展，julius validate 校验自定义规则

## 适用场景

- 渗透测试中发现开放端口后快速判定是否为 LLM 服务
- 攻击面清点资产中暴露的 Ollama/vLLM 等自托管推理端点
- 以 JSON 输出集成进自动化安全评估流水线

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **Julius** is an LLM service fingerprinting tool for security professionals. It detects which AI server software is
> L14: Unlike model fingerprinting tools that identify which LLM generated text, Julius identifies the **server infrastruc
> L78: Julius identifies 65 LLM platforms across self-hosted, gateway, MCP, RAG/orchestration, and cloud-managed categorie

## 星数曲线

```mermaid
xychart-beta
    title "praetorian-inc/julius 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 255 --> 260
    line [256, 257, 258, 259, 258, 259, 259]
```

2026-11-23 256 → 2026-12-22 259（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b4f254205284` · [字段定义](../../DATASET.md)*
