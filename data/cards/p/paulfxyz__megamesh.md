# paulfxyz/megamesh

⭐ 33 · Shell · MIT · 推送 2026-12-16 · [GitHub](https://github.com/paulfxyz/megamesh) · [官网](https://megamesh.sh) · 个人维护

**一键脚本/提示词/网页部署器：把 1GB VPS 变成个人 WireGuard VPN**

单个幂等 bash 脚本，在一台 1GB VPS 上部署加固的 WireGuard VPN：wg-easy 提供隧道与二维码管理界面，Caddy 负责自动证书，firewalld 默认 DROP 只开三个端口，topgrade 每周升级并带健康检查与回滚，另含 SSH key-only、fail2ban 等主机加固。提供三种入口：直接跑脚本、把 PROMPT.md 交给能经 SSH 执行命令的 AI agent、或用 megamesh.sh/deploy 网页部署器。面向想自建 VPN 的服务器用户。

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

- 同一程序的三种形态：bash 脚本、AI agent 提示词（PROMPT.md）、网页部署器
- 默认拒绝防火墙仅开 SSH/WireGuard/443 三个端口，fail2ban 防爆破
- topgrade 周级升级带健康检查与镜像回滚
- 幂等可重跑，全部设置经环境变量配置

## 适用场景

- 在一台廉价 VPS 上自建私人 WireGuard VPN
- 让 AI agent 按 PROMPT.md 经 SSH 完成整台服务器部署
- 替代商业 VPN 服务并保留可审计的每一行代码

## 场景标签

 · 领域:网络/自托管基础设施

## 证据(README 行号)

> L20:  DOOR 01 · YOU RUN SERVERS The script
> L21:  DOOR 02 · YOU HAVE AN AI AGENT The prompt
> L24:  One idempotent bash file, every setting an environment variable, nothing interactive. Read it, then run it as root

## 星数曲线

```mermaid
xychart-beta
    title "paulfxyz/megamesh 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 4 --> 35
    line [6, 16, 20, 23, 27, 28, 29, 30, 31, 32, 33, 33]
```

2026-11-24 6 → 2026-12-23 33（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `70fc241e86bd` · [字段定义](../../DATASET.md)*
