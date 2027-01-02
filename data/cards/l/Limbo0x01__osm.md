# Limbo0x01/osm

⭐ 189 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Limbo0x01/osm) · [官网](https://limbo0x01.github.io/osm/) · 个人维护

**终端里的 AI bug bounty agent：自动侦察并取证漏洞**

osm 是运行在终端的开源渗透测试 agent，覆盖 bug bounty、pentesting 与 CTF：读取目标范围后执行侦察（域名、主机、端口）、爬取测试并产出带证据的结论，可证明 IDOR、XSS、SSRF、SQL 注入、命令执行等漏洞类型，判定由 osm 自行校验而非模型决定。沙箱限制命令只能触达授权范围并隔离 API key，支持 HackerOne 等平台的范围导入与报告生成。Go 编写、无第三方模块依赖，203 个 playbook 与 86 个集成工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 203 个 playbook（skills）与 86 个集成工具
- 自行校验证据：PROVEN/NOT PROVEN 判定不依赖模型
- 沙箱隔离：范围外主机被防火墙阻断，API key 不可见
- 支持 Claude Code 通过 MCP 引导其工作

## 适用场景

- 对 bug bounty 项目范围内的目标自动侦察与漏洞验证
- 用 /fast-hunt 对单个域名做快速狩猎并出报告
- 打 CTF 时让 agent 以拿 flag 为目标运行对应工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L45: osm is an open-source bug bounty agent (bugbounty, pentesting and CTF). It runs real commands, reads what comes bac
> L5:  Give it a target that's in scope. It does the recon, hunts for bugs and proves them with real evidence.
> L6:  Any model: Claude, GPT, Gemini, OpenRouter, or one on your own machine.

## 星数曲线

```mermaid
xychart-beta
    title "Limbo0x01/osm 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 26 --> 201
    line [40, 80, 96, 109, 117, 138, 149, 157, 179, 187, 187]
```

2026-12-21 40 → 2027-01-02 187（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2c79b81bb334` · [字段定义](../../DATASET.md)*
