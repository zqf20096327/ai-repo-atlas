# hexamatic/pihole-mcp

⭐ 18 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hexamatic/pihole-mcp) · 个人维护

**让 AI 助手管理 Pi-hole v6 的 MCP 服务器（82 个工具）**

以单个 Go 二进制形式发布的 MCP 服务器，连接 Pi-hole v6 REST API，为 AI 助手提供 DNS 阻断、域名/列表/组管理、查询日志分析、DHCP、网络设备与备份恢复等 82 个工具（双实例为 84），另有 9 个 prompts 与 5 个 resources。支持多实例对比与带 dry-run 确认令牌的同步；提供只读模式（48 工具）与 toolsets 裁剪工具面；发布物带 cosign 签名与 SBOM。需配置 Pi-hole URL 与管理密码方可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 82 个工具覆盖约 95% 的 Pi-hole v6 REST API，含多实例 diff/sync
- PIHOLE_READ_ONLY 与 PIHOLE_TOOLSETS 两级收紧可调用工具面
- 多实例同步采用 dry-run 计划加 confirm token，漂移即拒绝应用
- 单一 Go 二进制，提供 Homebrew/Scoop/Docker/deb/rpm/预编译二进制多种安装方式

## 适用场景

- 用自然语言让 AI 助手暂停/恢复 DNS 阻断、排查某域名被哪个列表拦截
- 管理家庭网络中多台 Pi-hole 并对比、同步配置
- 变更配置前先用只读模式查询统计与网络设备信息

## 场景标签

 · 领域:网络管理/家庭实验室工具

## 证据(README 行号)

> L5: A production-grade MCP server for Pi-hole v6.
> L15: Gives AI assistants full control over your Pi-hole instance: DNS blocking, domain management, query analysis, stati
> L20: - **82 tools** (84 once a second Pi-hole is configured) covering roughly 95% of the Pi-hole v6 REST API, including 

## 星数曲线

```mermaid
xychart-beta
    title "hexamatic/pihole-mcp 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-07", "2026-12-14", "2026-12-22"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 17, 18, 18]
```

2026-11-23 14 → 2026-12-22 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dfa61e1d17e0` · [字段定义](../../DATASET.md)*
