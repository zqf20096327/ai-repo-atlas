# Link2theWorld/kyuu

⭐ 36 · Go · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Link2theWorld/kyuu) · [官网](https://link2theworld.github.io/kyuu/) · 个人维护 · 中文 README

**自托管 CTEM 安全工具：为小团队审计服务器与自托管 AI 栈暴露面**

单个 Go 二进制的持续威胁暴露管理（CTEM）工具，通过只读 SSH 与只读 API 检查 Linux/Windows 服务器、Docker、Kubernetes、云账户与自托管 AI 服务（Ollama、Open WebUI、LiteLLM 等），按可达性排序 N-day 漏洞，检查孤儿 SSH 密钥与离岗账号，评估六条 Zero Trust 法则，布置两级金丝雀诱饵，将自动扫描器引入隔离的 AI tarpit，并可经独立写身份执行可回滚的封锁与 Ed25519 签名的 DFIR 证据封存。面向无专职安全工程师的独立开发者、站长、homelab 用户与小团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态 Go 二进制 + 内嵌 SQLite，无 Elasticsearch/Kafka/Neo4j 依赖
- 只读审计 Ollama、Open WebUI、LiteLLM、vLLM、MCP Inspector 等自托管 AI 服务的暴露面
- 两级金丝雀诱饵与隔离 AI tarpit（硬性每日 LLM token 上限）
- Ed25519 + Merkle + STIX 2.1 DFIR 证据封存与可回滚的端口封锁

## 适用场景

- 无专职安全工程师的小团队持续排查服务器可达漏洞
- 审计自托管 AI 服务（模型网关、聊天 UI）的暴露端口与认证配置
- 用金丝雀诱饵与 tarpit 消耗并识别自动扫描器与 agent 探测
- 入侵后封存可验证的取证证据包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: KYUU — Self-hosted continuous threat exposure management (CTEM)
> L5: **Find, rank, and close the exposures attackers can actually reach on Linux and Windows servers, VPS, Docker, Kubern
> L117: |**Machine-speed recon & AI stack probing**|Ranks genuinely internet-reachable N-days (OSV + CISA KEV + EPSS) and 

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/kyuu 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 39
    line [3, 4, 7, 28, 32, 35, 36, 36]
```

2026-12-16 3 → 2027-01-02 36（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ef1628c3052f` · [字段定义](../../DATASET.md)*
