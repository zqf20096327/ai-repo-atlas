# mrlurix/zefira-panel

⭐ 17 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mrlurix/zefira-panel) · [官网](https://mrlurix.github.io/zefira-panel/) · 个人维护 · 中文 README

**给 VPN 销售运营者的多协议账号管理面板**

基于 FastAPI + SQLite 的 VPN 账号管理与销售面板，支持 VLESS-REALITY、VMess、Trojan、Shadowsocks、Hysteria2、WireGuard、OpenVPN 等 11 种协议，单用户可同时持有多种协议并合并为一个订阅链接（含 Clash YAML 格式）。提供用户流量/到期管理、多节点健康检查、REALITY 密钥生成与 SNI 轮换、BackPack 隧道（流量上限、重启计划）、作用域 API token、Telegram 通知、四语言界面。单 worker 强制运行；文件类协议仅以配置文件交付。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种协议并存，单订阅链接支持 base64 与 Clash YAML
- 面板内生成 REALITY 密钥、uTLS 指纹、Hysteria2 obfs/端口跳跃
- 作用域 API token（full/bot）与 72 套测试套件
- AES/Fernet 加密 VPN 凭据与订阅 token，审计日志

## 适用场景

- 在 VPS 上搭建多协议 VPN 账号销售面板
- 为 Telegram 机器人分配受限权限的开发者 API
- 管理伊朗/境外服务器间的 BackPack 隧道与流量配额

## 场景标签

 · 领域:网络代理/VPN 管理

## 证据(README 行号)

> L11: Simple panel for managing and selling VPN accounts. Started as a private tool for my own servers and cleaned up for
> L110: - AI assistant bubble: panel-only helper (Groq-first, OpenAI/Anthropic/Gemini/Ollama) for beginners.
> L15: Built with FastAPI + SQLite by default - no Docker required, just Python.

## 星数曲线

```mermaid
xychart-beta
    title "mrlurix/zefira-panel 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-14", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [17, 16, 17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9ccbbe835363` · [字段定义](../../DATASET.md)*
