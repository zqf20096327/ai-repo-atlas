# mechubsec/fwskillsshare

⭐ 13 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mechubsec/fwskillsshare) · [官网](https://mechub.org/projects/fwskillsshare/) · 组织维护

**面向网络与安全工程师的 36 个防火墙 agent 技能集**

面向防火墙与网络运维场景的 agent 技能集合，共 36 个，分五族：七厂商配置解析（Cisco/Fortinet/Palo Alto/Juniper/Check Point/SonicWall/OPNsense 归一为共享 schema）、Juniper SRX 运维手册（NAT/VPN/MNHA/远程接入）、跨厂商审计与 diff、PCI/HIPAA/CMMC 等合规映射（仅辅助审查、非审计）、Proxmox/KVM 上的 Security Director/ClearPass/vSRX 部署。技能以指令形式被 Claude Code/Codex/Hermes 等代理调用，转换输出为待人工复核的草稿，不直接提交到设备。安装脚本校验 SHA256 并仅从 release tag 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个技能分五族：解析、SRX 手册、跨厂商工具、合规、部署
- 七厂商配置归一为共享 schema，转换输出带逐节保真报告与 # CAVEAT 标注
- 输出永不直接提交设备，预共享密钥/证书以占位符替代并生成手动补录项
- 安装器按 CHECKSUMS.sha256 校验且仅从 release tag 运行

## 适用场景

- Palo Alto Expedition 停止支持后把多厂商配置迁移到 PAN-OS/FortiGate/ASA/SRX
- 对现网防火墙规则做 any-any、影子规则等基线审计
- 把防火墙配置映射到 PCI DSS/HIPAA/CMMC 控制项并整理证据
- 在 Proxmox 上部署 Security Director On-Prem 或 ClearPass

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: Agent skills for real firewall work: parsing, auditing, converting, running Juniper SRX, and deploying Security Dir
> L62: **36 skills** across five families, all model-invoked. Call one explicitly with `/srx-nat` (Claude Code, Hermes) or

## 星数曲线

```mermaid
xychart-beta
    title "mechubsec/fwskillsshare 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0915c8239c1d` · [字段定义](../../DATASET.md)*
