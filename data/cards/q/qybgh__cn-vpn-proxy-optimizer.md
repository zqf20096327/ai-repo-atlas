# qybgh/cn-vpn-proxy-optimizer

⭐ 34 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/qybgh/cn-vpn-proxy-optimizer) · 个人维护 · 中文 README

**为中国大陆用户调优 Clash/VPN/iOS 代理配置的 AI Agent Skill**

以 SKILL.md 形式分发的 AI Agent 技能包，供 Antigravity、Claude Code、Codex 等代理以自然语言调用，按 5 阶段闭环（只读体检→交互确认→离线预检→原子热切换→多维验收）治理代理与 VPN 配置。核心机制包括 4 关节点真机实测脚本、proxy-providers 本地多订阅聚合容灾、macOS DNS 写风暴分级治理、Shadowrocket 轻量 conf 导出；脚本为纯 Python 标准库零第三方依赖，含快照回滚与订阅信息脱敏约束。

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

- 4 关沙盒节点审计（OpenAI 门禁、Cloudflare 出口核验、Google 双重检测、Gemini 压测）
- 多订阅本地 proxy-providers 聚合与自动容灾切换
- macOS 企业 VPN 与 Clash 共存的三向 DNS 隔离及 DNS 风暴分级治理
- 一键导出遵守 iOS 50MB 内存红线的 Shadowrocket 配置

## 适用场景

- 让 AI Agent 一键体检并优化本机 Clash 分流配置
- 筛选并剔除 Google 判定地区不符的污染节点
- 公司 VPN 与个人代理共存不冲突、不断网
- 为 iPhone 小火箭生成轻量容灾配置

## 场景标签

 · 领域:网络工具/Agent Skill

## 证据(README 行号)

> L3: **面向中国大陆用户的 Clash / Mihomo、企业内网 VPN 与 iOS 小火箭全栈调优 AI Agent Skill**
> L19: 中国大陆开发者日常使用出海代理与 AI 工具时，往往不是「连不上」，而是反复踩进隐蔽的工程暗坑。本 Skill 让 AI Agent 按 **5 阶段安全闭环（只读体检 → 交互确认 → 离线预检 → 原子热切换 → 多维验收）*

## 星数曲线

```mermaid
xychart-beta
    title "qybgh/cn-vpn-proxy-optimizer 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 34
    line [19, 24, 25, 27, 29, 30, 33, 33]
```

2026-12-18 19 → 2027-01-02 33（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `761c89300ed3` · [字段定义](../../DATASET.md)*
