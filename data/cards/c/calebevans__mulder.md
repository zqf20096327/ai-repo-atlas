# calebevans/mulder

⭐ 126 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/calebevans/mulder) · 个人维护

**本地 DFIR 调查 agent 与 MCP 服务器：分析磁盘镜像、内存、流量与日志**

mulder 提供 MCP 服务器与自主调查 agent 两种形态，用于检验磁盘镜像、内存转储、数据包捕获与事件日志：可编目证据目录、关联 Windows 登录与进程活动、从流量中提取 DNS 查询；每个案件配备可搜索的 SQLite 数据库与工具调用审计日志。工具本地运行，证据目录以只读方式挂载。agent 生成 Markdown/HTML 报告并要求结论引用已记录的工具调用；可导出 IOC 与 ATT&CK Navigator 层。原生安装约需 2.2 GB 规则与工具下载。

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

- MCP server 形态经 Docker 或 uvx/Python 3.11+ 运行
- 自主 agent 分阶段调查并要求发现引用工具调用记录
- 案件数据持久化为 SQLite 数据库与 JSONL 审计日志
- 提供 NIST CFReDS 数据集上的调查基准结果

## 适用场景

- 对磁盘镜像与内存转储做本地数字取证检验
- 事件响应中关联登录与进程活动、提取 DNS 查询
- 生成引用工具调用记录的调查报告并导出 IOC

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: mulder is an MCP server for examining disk images, memory dumps, packet captures, and event logs.
> L64: The full distribution includes an agent that catalogs evidence, extracts records, correlates events across systems,

## 星数曲线

```mermaid
xychart-beta
    title "calebevans/mulder 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 111 --> 125
    line [112, 114, 115, 117, 118, 119, 120, 121, 122, 123, 124, 123, 124, 124]
```

2026-12-04 112 → 2027-01-02 124（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `80477667d736` · [字段定义](../../DATASET.md)*
