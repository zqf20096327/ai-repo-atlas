# praetorian-inc/julius

⭐ 270 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/praetorian-inc/julius) · [官网](https://www.praetorian.com/blog/introducing-julius-open-source-llm-service-fingerprinting/) · 组织维护

**给安全从业者识别网络端点上运行的 LLM 服务**

用 Go 编写的 LLM 服务指纹识别工具，面向渗透测试、攻击面发现与安全评估场景：向目标端点发送定向 HTTP 探测，按响应签名匹配，判定其上运行的是 Ollama、vLLM、LiteLLM 等 65 种 AI 服务器软件，并可进一步提取可用模型列表。支持单目标、文件输入与 stdin 管道，输出表格/JSON/JSONL；探测规则以 YAML 文件形式内嵌并可自定义扩展；识别结果带 1-100 特异性评分区分精确匹配与泛化匹配。整个识别过程本地运行，编译为单一可执行文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别 65 种 LLM 服务，覆盖自托管、网关、MCP、RAG 与云托管五类
- 基于 HTTP 探测与签名规则匹配，附带特异性评分（1-100）
- 识别后可通过 JQ 表达式提取端点上的可用模型列表
- 探测规则为 YAML 文件，可自行添加新服务检测；编译为单一二进制、离线运行

## 适用场景

- 渗透测试中发现开放端口时判定其上运行的 AI 服务
- 对多个端点批量做 LLM 服务攻击面侦察
- 把识别结果以 JSON/JSONL 接入现有安全扫描流水线

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **Julius** is an LLM service fingerprinting tool for security professionals. It detects which AI server software is
> L14: Unlike model fingerprinting tools that identify which LLM generated text, Julius identifies the **server infrastruc
> L78: Julius identifies 65 LLM platforms across self-hosted, gateway, MCP, RAG/orchestration, and cloud-managed categorie

## 星数曲线

```mermaid
xychart-beta
    title "praetorian-inc/julius 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 255 --> 271
    line [256, 257, 258, 259, 258, 259, 264, 270, 270]
```

2026-12-03 256 → 2027-01-02 270（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8d15bd8b502c` · [字段定义](../../DATASET.md)*
