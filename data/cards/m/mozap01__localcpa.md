# mozap01/localcpa

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mozap01/localcpa) · [官网](https://localcpa.app) · 个人维护

**面向 CPA 的本地记账/工作底稿应用，可接 Claude 等 agent**

运行于 Windows/Mac 的本地 write-up 与工作底稿应用：读取客户银行/卡对账单，输出精确到分的 $0.00 对账、Schedule C/1120/1120-S/1065/Schedule E 试算表、1099-NEC 清单及 Excel+zip 底稿装订包；本体 100% 离线运行于 127.0.0.1，不做任何云上传。另提供 73 个（47 核心+26 SMB）精确 Decimal 工具组成的 MCP server，可一键连接 Claude Desktop，或以 stdio/Streamable HTTP MCP 方式供 Claude Code、Cursor、Grok Bot 等 agent 无界面调用；桌面安装包无需 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 73 个 MCP 工具（47 核心+26 SMB）供 agent 调用，含零界面 agent 模式
- 100% 本地离线运行，无云上传/遥测，围绕 IRC § 7216 隐私合规设计
- 内置 Apex Plumbing 演示客户（12 个月合成对账单+审核异常）
- 本地开源权重模型在自带基准上 12/12 通过；Claude Desktop 一键连接

## 适用场景

- 事务所帮客户补账并出具税表试算底稿与 $0.00 银行对账
- 通过 Claude 等 agent 以对话方式探索账目、处理对账与底稿导出
- GASB 政府基金会计与 OMB Single Audit 的确定性工具链
- 在无网络环境下处理客户财务数据以规避 IRC § 7216 披露问题

## 场景标签

 · 领域:财务/会计软件

## 证据(README 行号)

> L17: > 3. **Explore with Claude Desktop (1-click connect) — or use LocalCPA standalone:** in LocalCPA, click **Load Samp
> L55: - **Who it's for:** CPAs, EAs, bookkeepers, auditors, and small-business owners who want **cash-basis catch-up & mo

## 星数曲线

```mermaid
xychart-beta
    title "mozap01/localcpa 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e0fdebdd0041` · [字段定义](../../DATASET.md)*
