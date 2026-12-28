# tyxak/remotepower

⭐ 86 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tyxak/remotepower) · [官网](https://remotepower.tvipper.com) · 个人维护

**自托管服务器集群监控与远程管理平台，AI 为可选层**

一个覆盖监控告警、CMDB、CVE 扫描、补丁管理、合规报告、工单与远程访问的自托管一体化平台，支持 Linux/Windows/macOS，Agent 仅出站轮询、托管主机不开监听端口。技术栈为 nginx + Python (gunicorn/Flask) + PostgreSQL，提供 Docker 部署与 rp CLI/TUI。AI 为可选层：可接入本地或云端模型做告警分诊与日志攻击迹象排查，也可完全关闭。单台小机器默认可管理约两百台主机。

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

- Agent 仅出站 HTTPS 轮询，托管主机无需开放入站端口
- CVE 扫描基于 OSV.dev，结合 CISA KEV 与 EPSS 优先级，支持 CycloneDX/SPDX SBOM 导出
- 可选 AI 层：告警分诊、只读调查、定时读取日志查找攻击迹象（AI hunt）
- 浏览器 SSH 终端、Proxmox/VMware/OpenShift 虚拟机生命周期管理、MCP server

## 适用场景

- 用一套自托管平台替代监控、CMDB、补丁、工单等多个独立工具
- 在家/lab 环境集中管理数十到数百台异构主机
- 对自有资产做 CVE 扫描与 CIS/STIG/PCI 合规检查
- 配置本地模型后让 AI 排查告警并输出带证据的结论

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L68: out, and remote management. AI is an optional layer — bring your own local or
> L69: cloud model, or leave it switched off. With a model configured, it can also
> L83: Node.js, no Redis, no Kubernetes. `install-server.sh` or `docker compose up`

## 星数曲线

```mermaid
xychart-beta
    title "tyxak/remotepower 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28"]
    y-axis "stars" 79 --> 87
    line [80, 81, 82, 83, 84, 85, 86, 86]
```

2026-11-29 80 → 2026-12-28 86（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0ac6a3dfaec8` · [字段定义](../../DATASET.md)*
