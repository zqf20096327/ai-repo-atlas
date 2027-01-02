# cottman99/ads-agent-bridge

⭐ 11 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/cottman99/ads-agent-bridge) · [官网](https://pypi.org/project/ads-agent-bridge/) · 个人维护 · 中文 README

**把 AI 客户端接入 Keysight ADS 的 MCP 自动化桥：复制链接即可让 AI 操作电路设计**

面向 Keysight ADS 用户的 MCP 自动化桥，覆盖 DE 原理图/版图/符号、Data Display（DDS）与 Momentum EM。工作流：在 ADS 内右键 Copy for AI 生成 eda:// 链接，粘贴或 @ 到 11 种已验证的 AI 客户端，经 5 个 MCP 工具（eda.context/docs/inspect/run/job）执行只读检查、单次 Ctrl+Z 的 live_patch 编辑和后台/隔离仿真；默认 save_policy 为 user_approval（不自动保存）。支持本机单机或 SSH 远程 ADS 服务器两种部署，通过 pipx/pip 安装，要求已许可的 ADS 2025+（Windows/Linux 主机）与 Python ≥3.10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Copy for AI 一键生成 eda:// 上下文链接，配合 11 种 AI 客户端使用
- 5 个统一 MCP 工具：Fast Lane 查询与 Exec Lane 治理化执行
- live_patch 以单次 db_uu.Transaction 实现一步撤销，save_policy 默认不自动保存
- 支持单机与 SSH 远程 Linux ADS 服务器两种拓扑，附 /ui 连接管理控制台

## 适用场景

- 让 AI 客户端读取并修改打开中的 ADS 原理图（如调谐 L1/C1）
- 从对话中触发 S 参数或 Momentum EM 仿真并回读结果
- 笔记本 AI 客户端通过 SSH 控制远程 Linux ADS 服务器

## 场景标签

 · 领域:EDA/电子设计自动化

## 证据(README 行号)

> L15: **ADS Agent Bridge (`v0.6.0a8.post2`)** is an open-source **MCP automation bridge for Keysight ADS**—covering **DE 
> L17: Paired with EDA Bridge Runtime (`>=0.6.0a8,<0.7`, Protocol v2), it connects **11 verified AI clients** (including *
> L137: ADS Agent Bridge implements **Protocol v2** behind the 5 unified MCP tools (`eda.context`, `eda.docs`, `eda.inspec

## 星数曲线

```mermaid
xychart-beta
    title "cottman99/ads-agent-bridge 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-24 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `15f10581f48f` · [字段定义](../../DATASET.md)*
