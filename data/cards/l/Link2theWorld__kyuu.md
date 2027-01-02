# Link2theWorld/kyuu

⭐ 36 · Go · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Link2theWorld/kyuu) · [官网](https://link2theworld.github.io/kyuu/) · 个人维护 · 中文 README

**单 Go 二进制的自托管 CTEM 工具，审计含自托管 AI 暴露面**

单静态 Go 二进制（内嵌 SQLite，默认只读）实现的持续威胁暴露管理工具，读取 Linux/Windows 服务器、Docker、K8s、云账户及自托管 AI 服务（Ollama、Open WebUI、LiteLLM、vLLM、MCP Inspector），按可达性排序 N-day 漏洞，审计 SSH 密钥与离管账户，评分 Zero Trust，并针对自动化扫描器与 agentic 攻击框架提供金丝雀陷阱、AI tarpit、可回滚阻断与 DFIR 证据包。面向无专职安全工程师的独立开发者与小型团队。非 SIEM/SOAR，无 hack-back。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 SSH/API 审计 + 可达性排序的 N-day 漏洞（OSV/CISA KEV/EPSS）
- 审计暴露的 Ollama/Open WebUI/LiteLLM/vLLM/MCP Inspector 实例与认证配置
- 两级金丝雀陷阱与隔离 DMZ AI tarpit（硬性每日 LLM token 上限）
- Ed25519+Merkle+STIX 2.1 DFIR 证据包，阻断操作可回滚

## 适用场景

- 定期审计自托管服务器与 AI 服务暴露面并获取修复命令
- 防护自动化扫描器和 agentic 渗透框架对公网主机的探测
- 在没有 SIEM 集群的前提下做小团队持续暴露管理

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Find, rank, and close the exposures attackers can actually reach on Linux and Windows servers, VPS, Docker, Kubern
> L20: KYUU inspects Linux and Windows servers, VPS instances, Docker hosts, Coolify/Dokploy/Portainer stacks, 1Panel and 
> L130: KYUU is built on an analysis of public security incidents since 2024 and of attacks against self-hosted AI infrast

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6c1e13d5a645` · [字段定义](../../DATASET.md)*
