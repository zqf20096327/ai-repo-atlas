# Link2theWorld/kyuu

⭐ 32 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Link2theWorld/kyuu) · [官网](https://link2theworld.github.io/kyuu/) · 个人维护 · 中文 README

**面向个人与小团队的自托管 CTEM 安全审计单二进制工具**

单 Go 二进制的自托管持续威胁暴露管理（CTEM）工具：通过只读 SSH 与只读 API 检查 Linux/Windows 服务器、VPS、Docker、Kubernetes、云账号与自托管 AI 服务（Ollama、Open WebUI、LiteLLM 等），按可达性排序 N-day 漏洞、审计孤儿 SSH 密钥、评分 6 条零信任法则、布置两层金丝雀诱饵、用隔离 AI tarpit 消耗自动扫描器，并封存 Ed25519 签名的 DFIR 证据包；写操作经独立身份执行且可回滚。面向无专职安全工程师的独立开发者、站长、homelab 与小团队。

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

- 只读 SSH/API 无代理审计 Linux、Windows、Docker、K8s 与自托管 AI 栈
- 可达性排序的 N-day 漏洞（OSV + CISA KEV + EPSS）
- 金丝雀诱饵、AI tarpit 与经批准的默认可回滚阻断
- Ed25519 + Merkle + STIX 2.1 证据封存与多 agent DFIR

## 适用场景

- 没有专职安全工程师的小团队定期审计服务器暴露面
- 自托管 Ollama/Open WebUI 服务检查端口暴露与认证配置
- 用蜜罐与 tarpit 记录并消耗自动化扫描行为
- 入侵后封存可验证的主机与容器取证证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18: **Read-only checks that put the problems attackers can reach first, with the commands that fix them.** Built for so
> L20: KYUU inspects Linux and Windows servers, VPS instances, Docker hosts, Coolify/Dokploy/Portainer stacks, 1Panel and 
> L115: |**Machine-speed recon & AI stack probing**|Ranks genuinely internet-reachable N-days (OSV + CISA KEV + EPSS) and 

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/kyuu 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1 --> 34
    line [3, 4, 7, 28, 32]
```

2026-12-16 3 → 2026-12-28 32（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `71dde90ae2e0` · [字段定义](../../DATASET.md)*
