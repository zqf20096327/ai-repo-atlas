# nullx33/monomi

⭐ 10 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/nullx33/monomi) · 个人维护

**被动域名侦察工具，用 Claude 生成威胁情报分析**

MONOMI 收集目标域名的公开足迹：并行询问 crt.sh、Cert Spotter、AlienVault OTX、subdomain.center、HackerTarget、AnubisDB、Chaos 七个子域来源，默认完全被动（只读证书透明度日志），可选 --enrich/--ports 等步骤加入 DNS 查询或主动探测。结果去重合并后交由 Claude 生成通俗分析：基础设施组织方式、值得关注的点、可能的入侵路径与优先修复建议，并提供 MCP 服务器供终端审批调用。来源失败自动回退、保存副本、按源保留变更历史。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个子域来源并行收集，合并去重并标注每源的完整/部分状态
- Claude 生成通俗英文分析（攻击路径、修复优先级），并提供 MCP 服务器
- 默认完全被动，主动检查需显式指定并受 --scope 限制与 MCP 终端审批
- 来源失败自动回退到 30 天内保存副本，按源维护变更历史（GONE/NEW/FILL 判定）

## 适用场景

- 对自有域名做外部攻击面盘点与暴露服务排查
- 漏洞赏金项目中收集目标子域并导入 subfinder/BBOT 结果
- 借助 Shodan InternetDB 数据梳理开放端口与已知 CVE
- 通过 MCP 在 Claude 桌面端触发侦察并逐项审批主动检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **MONOMI: passive attack surface recon and IP threat-intel, with AI-written analysis and an MCP server, by Nullx33.*
> L5: Most recon tools hand you a raw list of hostnames. MONOMI collects a domain's public footprint and then has Claude e

## 星数曲线

```mermaid
xychart-beta
    title "nullx33/monomi 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8bec38e011b6` · [字段定义](../../DATASET.md)*
