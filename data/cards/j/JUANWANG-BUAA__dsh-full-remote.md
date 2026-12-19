# JUANWANG-BUAA/dsh-full-remote

⭐ 52 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/JUANWANG-BUAA/dsh-full-remote) · [官网](https://www.npmjs.com/package/dsh-full-remote) · 个人维护 · 中文 README

**DeepSeek Harness 的远程访问网关插件：带审计的手机端安全接入**

dsh-full-remote 是 DeepSeek Harness 的插件，在 Harness Web 服务器前放置一个带认证的反向代理，使 Web UI 可通过公网隧道或局域网设备访问，同时保留 settings、credentials、目录浏览等特权 API。机制包括：重写 Host/Origin 以通过回环信任检查、192-bit 访问令牌、每设备会话 Cookie（可即时吊销）、一次性 QR 邀请、IP 锁定、CIDR 白名单、JSONL 审计日志，以及可选的 Cloudflare 快速隧道。README 声明官方 0.3.0+ 已原生覆盖基本远程访问，本插件定位为零中继、MIT 许可、可审计的自托管网关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 反向代理重写 Host/Origin，使特权 RPC（settings/credentials/目录浏览）通过回环检查
- 每设备会话 Cookie、一次性 QR 邀请（15 分钟过期、不含常驻令牌）、per-IP 暴力锁定与 CIDR 白名单
- 结构化 JSONL 审计日志与面板内查看器，支持 JSON 导出与 8MB 轮转
- 面板一键启动 Cloudflare 快速隧道（校验 SHA256 的固定版本 cloudflared 缓存）

## 适用场景

- 在手机上通过二维码安全访问家中的 Harness Web UI 并使用设置/凭据等特权功能
- 自托管环境下以可审计的网关向公网暴露本地服务
- 通过 SSH/frp/ngrok/Tailscale 等已有隧道接入代理目标端口

## 场景标签

 · 领域:LLM 基础设施/远程接入网关

## 证据(README 行号)

> L19: `dsh-full-remote` is a plugin for
> L21: places an authenticated reverse proxy in front of the Harness Web server,
> L36: - **Where `dsh-full-remote` fits:** Continues to be maintained and kept compatible with official DSH (`0.3.0-rc.2`)

## 星数曲线

```mermaid
xychart-beta
    title "JUANWANG-BUAA/dsh-full-remote 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-10", "2026-12-12", "2026-12-19"]
    y-axis "stars" 50 --> 53
    line [51, 52, 51, 52, 52]
```

2026-11-20 51 → 2026-12-19 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7433de7e7971` · [字段定义](../../DATASET.md)*
