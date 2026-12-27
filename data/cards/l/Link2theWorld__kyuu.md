# Link2theWorld/kyuu

⭐ 28 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Link2theWorld/kyuu) · [官网](https://link2theworld.github.io/kyuu/) · 个人维护 · 中文 README

**自托管 CTEM 安全审计工具：为小团队发现可达暴露面**

单 Go 二进制的持续威胁暴露管理（CTEM）工具，面向无专职安全工程师的个人开发者与小型团队。通过只读 SSH 与 API 审计 Linux/Windows 主机、Docker、K8s、云账户及自托管 AI 服务（Ollama、Open WebUI、LiteLLM 等），按可达性排序 N-day 漏洞（OSV/KEV/EPSS），布置双层蜜罐诱饵与 AI tarpit，支持经独立写身份直接封锁暴露端口与外联，输出 Ed25519 签名的 DFIR 证据包。嵌入 SQLite，无需 Elasticsearch/Kafka 等外部组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 Agent 只读 SSH/API 审计，覆盖主机、容器、K8s、云账户与自托管 AI 栈
- 基于 OSV + CISA KEV + EPSS 的可达性漏洞排序
- 双层蜜罐陷阱、隔离 DMZ 的 AI tarpit（含 LLM token 日上限）
- kyuu-enforce 独立写身份实现可回滚的直接封锁与 Ed25519 签名取证证据包

## 适用场景

- 个人服务器与 homelab 定期排查可达漏洞与遗留 SSH 密钥
- 自托管 Ollama/Open WebUI/LiteLLM 服务暴露面与鉴权配置审计
- 针对自动化扫描器与 agentic 攻击框架布置蜜罐与 tarpit 防御
- 事件发生后封存可验证的 DFIR 证据包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: KYUU — Self-hosted continuous threat exposure management (CTEM)
> L5: **Find, rank, and close the exposures attackers can actually reach on Linux and Windows servers, VPS, Docker, Kubern
> L18: **Low-cost defense that forces attackers to pay far more.** Built for solo developers, site owners, homelab operato

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/kyuu 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1 --> 30
    line [3, 4, 7, 28]
```

2026-12-16 3 → 2026-12-27 28（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `85fb589cb3ee` · [字段定义](../../DATASET.md)*
