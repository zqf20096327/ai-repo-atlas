# JacobJandon/OnionClaw

⭐ 137 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/JacobJandon/OnionClaw) · [官网](https://github.com/JacobJandon/OnionClaw) · 个人维护

**给安全团队的暗网 OSINT 工具：AI agent 搜 Tor 并写报告**

以 OpenClaw skill 和独立终端工具两种形式运行，通过 7 个 Python 脚本暴露 Tor OSINT 能力：验证 Tor 连接、轮换出口节点、探测 17 个暗网搜索引擎、多引擎并发搜索、抓取 .onion 页面、LLM 分析（4 种模式）以及一条命令跑完完整 Robin 流水线（检索→过滤→抓取→分析出报告）。v2.4 增加持续监控集群，聚合 ransomware.live、CISA KEV 等来源并输出 webhook 告警与 STIX 导出。LLM key 可选，无 key 时多数命令仍可运行；仅读取公开页面，不购买不发帖，屏蔽儿童虐待内容搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个命令覆盖 Tor 连接验证、身份轮换、17 引擎搜索与页面抓取
- Robin 流水线一步完成检索、过滤、抓取与 LLM 分析报告
- 无 LLM key 时搜索/抓取/验证命令照常工作，可配 Ollama 本地推理
- 监控集群聚合 ransomware.live/CISA KEV/mempool.space 并输出 webhook 告警与 STIX/ATT&CK 映射

## 适用场景

- 检查公司名称或数据是否出现在暗网售卖页面
- 跟踪勒索软件组织的受害披露与钱包变动
- 对指定 .onion 站点做持续内容变更监控
- 安全团队做 Tor 网络的威胁情报收集与 IOC 汇总

## 场景标签

`网络安全` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L17: OnionClaw lets an AI assistant search those pages and write a short report with the places it found. A security tea
> L28: OnionClaw gives AI agents full access to the Tor network and .onion hidden services. It runs as an OpenClaw skill (
> L58: |`ask.py`|LLM OSINT analysis of scraped content (4 modes)|

## 星数曲线

```mermaid
xychart-beta
    title "JacobJandon/OnionClaw 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 122 --> 138
    line [123, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 137, 137]
```

2026-12-03 123 → 2027-01-01 137（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a0f02f94caa6` · [字段定义](../../DATASET.md)*
