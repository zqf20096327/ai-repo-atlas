# calebevans/mulder

⭐ 114 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/calebevans/mulder) · 个人维护

**本地 DFIR 调查 agent 与 MCP 服务器：分析磁盘镜像、内存与流量取证**

以 MCP 服务器形式在本地检查磁盘镜像、内存转储、数据包捕获与事件日志：工具可将证据目录编目、将 Windows 登录与进程活动关联、从流量中提取 DNS 查询，每个案件有可搜索的 SQLite 数据库与工具调用审计日志。完整发行版含自主调查 agent，按阶段校验并要求结论引用工具调用记录，输出 Markdown/HTML 报告与 IOC、ATT&CK Navigator 层导出。提供 Docker 镜像与 pipx/uv 原生安装；提取器 setup 需下载约 2.2 GB 规则与工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器模式，工具本地运行，证据目录只读挂载
- 每个案件含可搜索 SQLite 数据库与工具调用 JSONL 审计日志
- 自主调查 agent 输出 Markdown/HTML 报告及 IOC、ATT&CK Navigator 层导出
- 在 NIST CFReDS 数据集上发布分模型调查基准

## 适用场景

- 对磁盘镜像、内存转储与 pcap 做本地数字取证调查
- 通过 MCP 客户端在对话中调用取证工具检查证据
- 事件响应中关联 Windows 登录与进程活动并生成报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: mulder is an MCP server for examining disk images, memory dumps, packet captures, and event logs.
> L64: The full distribution includes an agent that catalogs evidence, extracts records, correlates events across systems,

## 星数曲线

```mermaid
xychart-beta
    title "calebevans/mulder 星数(近 9 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-10"]
    y-axis "stars" 102 --> 115
    line [103, 106, 107, 108, 109, 110, 111, 112, 114]
```

2026-11-11 103 → 2026-12-10 114（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `152de4491af8` · [字段定义](../../DATASET.md)*
