# calebevans/mulder

⭐ 119 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/calebevans/mulder) · 个人维护

**本地 DFIR 调查 agent 与 MCP 服务器：分析磁盘镜像、内存与流量**

mulder 以 MCP 服务器和自主调查 agent 两种形态运行于本地：前者通过 stdio 供 MCP 客户端调用取证工具，后者按阶段编目证据、提取记录、跨系统关联事件并生成报告，要求结论引用已记录的工具调用。每个案件带有可搜索的 SQLite 数据库和 JSONL 审计日志，支持后台提取任务的状态共享与多服务器观察。MCP 镜像经 Docker 运行（Linux AMD64/ARM64），原生安装需 Python 3.11+ 与 sleuthkit、yara 等取证二进制；部分提取器需额外数据文件（约 2.2 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形态：本地 stdio 运行，提供 scan_evidence/open_case 等取证工具
- 自主调查 agent：分阶段执行、检查每阶段、报告引用工具调用记录
- 每个案件对应可搜索 SQLite 数据库与 JSONL 审计日志
- 附带 NIST CFReDS 案例的基准测试记录（日志/报告/评分卡）

## 适用场景

- 对磁盘镜像、内存转储、pcap 与 Windows 事件日志做事件响应调查
- 把取证工具接入支持本地 stdio 的 MCP 客户端
- 让 agent 自主完成证据编目并输出 Markdown/HTML 报告
- 导出威胁情报指标（IOC）与 ATT&CK Navigator 层

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: mulder is an MCP server for examining disk images, memory dumps, packet captures, and event logs.
> L64: The full distribution includes an agent that catalogs evidence, extracts records, correlates events across systems,
> L72: pipx install "mulder-dfir[forensics]"

## 星数曲线

```mermaid
xychart-beta
    title "calebevans/mulder 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 107 --> 120
    line [108, 109, 110, 111, 112, 114, 115, 117, 118, 119]
```

2026-11-19 108 → 2026-12-18 119（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e25c946cb3fb` · [字段定义](../../DATASET.md)*
