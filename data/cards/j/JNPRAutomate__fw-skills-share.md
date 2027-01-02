# JNPRAutomate/fw-skills-share

⭐ 13 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/JNPRAutomate/fw-skills-share) · 组织维护

**面向网络与安全工程师的 36 个防火墙 agent 技能集**

为网络与安全工程师提供 36 个可装入 AI agent（Claude Code、Codex、Hermes）的技能包，按解析、SRX 运维手册、跨厂商工具、合规映射、虚拟化部署五个家族组织。核心机制：七家厂商配置解析到统一中间 schema，转换技能基于该 schema 生成目标配置并附逐节保真度报告；敏感字段（预共享密钥、证书、管理密码）以占位符替代。限制：21/36 个包通过独立技术评审，Check Point、SonicWall、OPNsense 解析器为未测试草稿；输出为草稿，需人工复核，不提交到设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七厂商配置解析到共享 schema（Cisco/Fortinet/Palo Alto/Juniper/Check Point/SonicWall/OPNsense）
- 跨厂商配置迁移与逐节保真度报告（converted/converted-with-caveats/manual-not-converted）
- 21 个 SRX 运维手册覆盖 NAT、IPsec、ADVPN、AutoVPN、MNHA 等
- 合规映射技能覆盖 PCI DSS、HIPAA、CMMC、CIS、ISO 27001、SOC 2、DISA STIG

## 适用场景

- Palo Alto Expedition 停止支持后把配置迁移到 PAN-OS/FortiGate/ASA/SRX
- 审计防火墙规则库的 any-any、影子规则与日志缺失
- 把防火墙配置映射到合规控制项并整理证据
- 在 Proxmox/KVM 上部署 Security Director On-Prem、ClearPass、vSRX/cSRX

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Agent skills for real firewall work: parsing, auditing, converting, running Juniper SRX, and deploying Security Dir
> L59: **36 skills** across five families, all model-invoked. Call one explicitly with `/srx-nat` (Claude Code, Hermes) or

## 星数曲线

```mermaid
xychart-beta
    title "JNPRAutomate/fw-skills-share 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 13, 13]
```

2026-12-09 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `050114b1e2a8` · [字段定义](../../DATASET.md)*
