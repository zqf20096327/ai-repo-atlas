# EvilFreelancer/secas

⭐ 16 · Makefile · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/EvilFreelancer/secas) · 个人维护

**把 AI 编码代理配置为授权安全测试助手：35 个安全技能+工具链+靶场**

以仓库形式交付的 AGENTS.md 代理配置包：通过 AGENTS.md 策略文件（授权门、范围白名单、硬拒绝清单、逐命令审批）约束 AI 编码代理，配合 35 个覆盖侦察、渗透测试、代码/二进制审计、DFIR、检测工程与报告的 Agent Skills，以及一个装载完整安全工具链的 Kali Docker 容器和本地 Metasploitable 3 靶机。所有操作仅限授权安全测试场景，容器仅回环/操作员授权目标可见。无 Docker 时提供 apt/dnf/pacman/brew 主机安装回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个按攻击生命周期分组的 Agent Skills（每能力一个，无重复）
- AGENTS.md 强制授权门、范围验证与硬拒绝清单
- Kali 工具链容器 + Metasploitable 3 本地靶场（QEMU 仅回环暴露）
- 支持 Claude Code/Cursor/pi/Codex 等读取 AGENTS.md 的代理，通过符号链接共享技能

## 适用场景

- 在授权渗透测试中让 AI 代理辅助侦察、利用与提权
- 蓝队用 AI 辅助威胁狩猎、告警分诊、编写 YARA/Sigma 规则
- 搭建本地隔离靶场练习 DFIR 与检测工程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: compatible tool) into an **authorized information-security assistant**. It ships
> L10: 2. **35 curated Agent Skills** that give the agent expert methodology for the
> L120: - **Advisory mode** (default) - analyze pasted output, plan, threat-model,

## 星数曲线

```mermaid
xychart-beta
    title "EvilFreelancer/secas 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-22", "2027-01-01"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-03 14 → 2027-01-01 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e76972db9436` · [字段定义](../../DATASET.md)*
