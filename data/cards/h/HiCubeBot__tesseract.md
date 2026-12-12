# HiCubeBot/tesseract

⭐ 3 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/HiCubeBot/tesseract) · 个人维护

**多节点 Caddy 反向代理的统一 Web 管理界面**

集中管理多台 Caddy 服务器的 Web 界面：公网主机自动签发 Let's Encrypt 证书，私网服务通过每设备客户端证书（mTLS）控制访问，内置 Coraza WAF（OWASP 规则集）与 IP/国家过滤、自动封禁。各节点经 agent 出站连接控制器，支持 NAT 后部署；提供集中日志、审计、Prometheus 指标、加密备份、SSO/LDAP 等运维能力。界面与详细文档为德语。通过 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mTLS 设备证书代替 VPN 访问私网服务
- 内置 Coraza WAF（OWASP Core Rule Set）与自动封禁
- 多节点经 agent 出站连接，NAT 后无需开放管理端口
- 集中日志、审计日志、Prometheus 指标与加密备份

## 适用场景

- 统一管理多台 VPS/NAS 上的 Caddy 反向代理
- 在家用服务不经 VPN 的情况下授权设备访问私网服务
- 为自托管服务配置 WAF、IP 过滤与访问统计

## 场景标签

 · 领域:网络/基础设施运维

## 证据(README 行号)

> L3: **One web interface for all your Caddy nodes** – an alternative to Nginx Proxy Manager (NPM),
> L66: Requirements: a Linux server (amd64 or arm64) with Docker Compose ≥ 2.24, ports 80 and 443,

## 星数曲线

```mermaid
xychart-beta
    title "HiCubeBot/tesseract 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `b8af5f3cc967` · [字段定义](../../DATASET.md)*
