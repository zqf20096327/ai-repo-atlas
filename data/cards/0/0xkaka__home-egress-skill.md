# 0xkaka/home-egress-skill

⭐ 47 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/0xkaka/home-egress-skill) · [官网](https://vpsding.com/ip/) · 个人维护 · 中文 README

**住宅出口 IP 核验 CLI 与 Agent 技能：验证出口 IP、审计 VPN 配置并导出代理路由**

由一个便携 SKILL.md agent 技能与零依赖 Python CLI 组成：通过 3 次 curl 探针结合 HTTPS IPQuery 与本地反查 DNS 验证住宅出口 IP，输出延迟统计与布尔检查项；支持跨会话 JSONL 账本记录 IP 漂移；对不可信 .ovpn 配置做白名单审计并生成过滤副本；提供 URnetwork API 客户端与 VPN Gate 部署模式判定，可导出 Clash/sing-box/Shadowrocket/curl/proxy URI 格式。面向 AI agent 与人类用户，安装到 Claude Code、Codex、Cursor 等 agent 环境，或经 pipx/uv 作为独立 CLI 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 探针证据式出口 IP 检查，支持 --strict 与 JSONL 账本漂移追踪
- 白名单方式审计不可信 .ovpn 配置并输出 0600 过滤副本
- URnetwork 客户端：登录、定位供应商、自动筛选并导出多种代理配置格式
- 零运行时第三方依赖，Python 3.9+ 即可运行

## 适用场景

- 验证家庭宽带出口代理的真实出口 IP 并留审计账本
- 在导入前审计来自 VPN Gate 等来源的 .ovpn 配置安全性
- 为 Clash/sing-box 等客户端导出 URnetwork 托管代理路由
- 让 AI agent 以结构化 JSON 输出执行出口 IP 检查任务

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: `home-egress-skill` packages a portable `SKILL.md` agent skill and a zero-dependency Python 3.9+ CLI (`skills/home-
> L15: - **Evidence-based exit checks (`check-ip`)**: Runs 3 full `curl` probes (no ambient proxy leakage, no argv credent
> L25: Install into Antigravity, Claude Code, Codex, Cursor, Hermes, Grok, OpenClaw, or `~/.agents/skills`:

## 星数曲线

```mermaid
xychart-beta
    title "0xkaka/home-egress-skill 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 50
    line [16, 22, 24, 25, 46, 47, 47]
```

2026-12-16 16 → 2027-01-01 47（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `59559b1b8bc1` · [字段定义](../../DATASET.md)*
