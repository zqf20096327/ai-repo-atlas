# juju-w/qmt-mcp

⭐ 13 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/juju-w/qmt-mcp) · 个人维护 · 中文 README

**把 QMT 行情/账户变成 MCP 服务，供 AI Agent 调用**

将依赖 Windows QMT 终端的 xtquant 封装为 MCP 服务：支持 Windows x64 原生启动器与 Linux/NAS 上 Docker+Wine 两种运行方式，通过 Streamable HTTP 向 Codex、Claude Code、自建 Agent 及 qmtctl CLI 提供行情快照、K线、合约搜索、智能选股、期权与账户只读查询等工具，附带交互式 K线 MCP App、OAuth 2.1 鉴权与工具面裁剪。不含下单/撤单工具；账户查询需券商开通程序化权限。项目已于 2026-12-15 起暂停维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 2026-07-28 Streamable HTTP 暴露行情/账户工具，支持 MCP Tasks、工具分页与 gzip
- 支持中文合约名/拼音首字母模糊搜索与智能选股、ETF 筛选
- Windows 原生启动器与 Docker+Wine appliance 两种部署方式，docker compose 一键启动
- qmtctl 单文件 Go CLI 支持人工排障、脚本与 CI

## 适用场景

- 让 AI Agent 通过自然语言查询 A 股行情、ETF 与板块数据
- 在 Linux/NAS 上常驻多个隔离的 QMT 实例供自动化调用
- 用 qmtctl 在脚本或 CI 中做行情数据 smoke 测试

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L18: **把依赖 Windows QMT 终端的 `xtquant`，变成 Agent 可以直接调用的 MCP 服务。**
> L22: Code、自建 Agent 和 `qmtctl` 都通过 Streamable HTTP MCP 获取行情和可选的账户
> L42: 项目当前专注于**行情、研究数据和账户只读查询**，没有下单、撤单或划转工具。

## 星数曲线

```mermaid
xychart-beta
    title "juju-w/qmt-mcp 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-26 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0a4f4fd0afaa` · [字段定义](../../DATASET.md)*
