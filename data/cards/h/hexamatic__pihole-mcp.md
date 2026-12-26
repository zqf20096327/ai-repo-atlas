# hexamatic/pihole-mcp

⭐ 18 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hexamatic/pihole-mcp) · 个人维护

**让 AI 助手通过 MCP 管理 Pi-hole v6 的 Go 服务器**

面向 Pi-hole v6 REST API 的 MCP 服务器，以单个 Go 二进制分发，暴露 82 个工具、9 个 prompt 和 5 个资源，覆盖域名、列表、分组、DHCP、查询日志、Teleporter 备份等约 95% 的 API。支持多实例对比与带 dry-run/确认令牌的同步；PIHOLE_READ_ONLY=true 可锁定为只读（48 个工具），PIHOLE_TOOLSETS 进一步收窄工具面。配置经环境变量完成，提供 -check 自检命令验证连通与凭据。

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

- 82 个工具覆盖约 95% 的 Pi-hole v6 REST API
- 只读模式在每个调用层面强制执行，而非仅隐藏工具列表
- 多实例 diff/sync，写入前提供 dry-run 计划与确认令牌
- 发布物带 cosign 签名、SPDX SBOM 与 SLSA 构建溯源

## 适用场景

- 用自然语言暂停/恢复 DNS 拦截并排查误封域名
- 让 AI 助手比对并同步两台 Pi-hole 的配置
- 修改配置前先备份（Teleporter 导出）
- 盘点网络上 Pi-hole 未识别的设备

## 场景标签

 · 领域:网络管理/家庭实验室工具

## 证据(README 行号)

> L5: A production-grade MCP server for Pi-hole v6.
> L16: Gives AI assistants full control over your Pi-hole instance: DNS blocking, domain management, query analysis, stati
> L24: - **Listed in the official MCP Registry** as `io.github.hexamatic/pihole-mcp`, installable by name from any client 

## 星数曲线

```mermaid
xychart-beta
    title "hexamatic/pihole-mcp 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-07", "2026-12-14", "2026-12-26"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-27 15 → 2026-12-26 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f1b2b7dfa6ee` · [字段定义](../../DATASET.md)*
