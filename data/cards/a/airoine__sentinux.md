# airoine/sentinux

⭐ 5 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/airoine/sentinux) · 个人维护

**面向 Ubuntu/Debian/Fedora 的只读安全审计 CLI 与 GTK4 桌面工具**

为 Ubuntu、Debian、Fedora 工作站与服务器提供只读安全健康检查：覆盖包 CVE（OSV.dev）、SSH/防火墙/内核加固项、Docker/Flatpak/Snap 沙箱风险、明文网络泄漏检测（tcpdump）与硬件盘点。严格只读，修复以生成的 Bash 脚本交付，默认 dry-run、需 --apply 执行；所有命令记录在 Command Log。AI 完全可选：可纯离线（None）、接本地推理后端或云 API，云请求前经隐私脱敏层并 fail-closed 拦截残留密钥。以 .deb/.rpm 原生包安装，GUI 与 CLI 功能一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 严格只读审计，全部执行命令记录于 sentinux log 可查
- AI 可选：纯离线 / Ollama 等本地推理 / 云 API 均可
- 生成只读修复 .sh 脚本，默认 dry-run、需显式 --apply
- 明文流量泄漏检测（密钥/API key/信用卡号，自动脱敏）

## 适用场景

- 给 Linux 工作站或服务器做只读安全体检
- 检查 Docker 端口绕过防火墙等暴露风险
- 无代理方式经 SSH 审计远程服务器
- 审计 .env/.aws 等文件与 shell 历史中的密钥泄漏

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: > **Sentinux** gives you a fast, transparent security health check for your **Ubuntu, Debian, or Fedora** workstati
> L61:  - Checks SSH configuration, real inbound host firewall filtering (including Docker-only chain detection and IPv4-v
> L74: - **Pluggable Local or Cloud AI + Dynamic Model Discovery**:

## 星数曲线

```mermaid
xychart-beta
    title "airoine/sentinux 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-28 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f9288f1a76a9` · [字段定义](../../DATASET.md)*
