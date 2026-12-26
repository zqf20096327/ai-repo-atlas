# paulfxyz/megamesh

⭐ 33 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/paulfxyz/megamesh) · [官网](https://megamesh.sh) · 个人维护

**一键把 1GB VPS 变成自带 Web UI 的个人 WireGuard VPN**

单个幂等 bash 脚本，在全新 VPS 上部署 WireGuard 隧道（wg-easy v15 提供 Web 管理界面与二维码）、Caddy 自动签发 TLS 证书、firewalld 默认拒绝且只开三个端口、fail2ban 防爆破、topgrade 每周升级并带健康检查与镜像回滚。所有设置为环境变量，重跑保留既有选择。提供三种使用入口：直接跑脚本、将 PROMPT.md 交给可执行 SSH 命令的 AI agent、或经 megamesh.sh/deploy 网页部署器完成（根密码临时经其传输，端点无状态）。支持四发行版，Web 部署路径不会锁定 SSH 密码登录。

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

- 一个幂等 bash 文件完成 VPN、防火墙、证书与升级的全套部署
- 每周 topgrade 定时升级，含健康检查与容器镜像回滚
- 提供 PROMPT.md 让 AI agent 通过 SSH 执行部署
- 网页部署器四步完成安装并自动更换根密码

## 适用场景

- 在低价 1GB VPS 上自建专属 WireGuard VPN
- 不想手写配置，让 AI agent 代替自己完成服务器加固
- 只想填表单点鼠标就拿到可用的 VPN

## 场景标签

 · 领域:网络/自托管服务器运维

## 证据(README 行号)

> L17:  Renting a tunnel, you are a subscriber : a shared exit, a privacy policy you take on faith, a company you cannot a
> L38: Megamesh is the opinionated remainder. WireGuard for the tunnel, wg-easy for the profiles and QR codes, Caddy for t
> L69: Open `PROMPT.md`, fill in the server block (IP, root password, OS, domain, email, your public key), paste it into a

## 星数曲线

```mermaid
xychart-beta
    title "paulfxyz/megamesh 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 4 --> 35
    line [6, 16, 20, 23, 27, 28, 29, 30, 31, 32, 33, 33]
```

2026-11-27 6 → 2026-12-26 33（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7f2fcf2905ac` · [字段定义](../../DATASET.md)*
