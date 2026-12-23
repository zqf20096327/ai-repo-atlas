# 0xkaka/home-egress-skill

⭐ 22 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/0xkaka/home-egress-skill) · [官网](https://vpsding.com/ip/) · 个人维护 · 中文 README

**验证住宅出口 IP、审计 OpenVPN 配置的 Agent 技能与 CLI**

提供 SKILL.md 格式的 agent 技能与零运行时依赖的 Python CLI（Python 3.9+），功能包括：3 次 curl 探针的出口 IP 验证（HTTPS 查询 api.ipquery.io 加本地反向 DNS，输出延迟统计与布尔检查项）、跨会话 JSONL 台账汇总与 IP 漂移检测、OpenVPN 配置白名单审计并输出过滤副本、URnetwork API 客户端与 Clash/Mihomo、sing-box、Shadowrocket、curl、代理 URI 格式导出，以及 VPN Gate 4 模式部署建议。凭据与导出文件使用 0600 私有权限。可通过 npx skills add 安装到多个 agent 宿主，或用 pipx/uv 安装 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 探针出口 IP 验证，输出延迟统计与布尔检查项，--strict 失败返回退出码 3
- OpenVPN 配置白名单审计，拦截危险指令并生成 0600 过滤副本
- URnetwork 代理导出为 Clash/Mihomo、sing-box、Shadowrocket、curl 与标准代理 URI
- 零第三方运行时依赖，可安装为 Claude Code、Codex、Cursor 等宿主的 agent 技能

## 适用场景

- 验证本地 Clash/Mihomo/sing-box 代理监听的实际出口 IP 是否为住宅宽带
- 在不可信的 .ovpn 或 VPN Gate Base64 配置使用前做安全审计
- 跨会话记录出口 IP 并在漂移时触发告警
- 从确认的资产条件出发选择 vpngate-auto-sub 部署模式

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: `home-egress-skill` packages a portable `SKILL.md` agent skill and a zero-dependency Python 3.9+ CLI (`skills/home-
> L25: Install into Antigravity, Claude Code, Codex, Cursor, Hermes, Grok, OpenClaw, or `~/.agents/skills`:
> L28: npx skills add 0xkaka/home-egress-skill

## 星数曲线

```mermaid
xychart-beta
    title "0xkaka/home-egress-skill 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 15 --> 23
    line [16, 22, 22]
```

2026-12-16 16 → 2026-12-23 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `5e04e2e3a73d` · [字段定义](../../DATASET.md)*
