# Weaxs/stock-analysis-plugin

⭐ 125 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**给 AI Agent 提供股票研究工具的插件：覆盖六个市场的分析、筛选与回测**

以插件/MCP 服务形式接入 AI Agent 宿主的股票研究工具集，包含工具（描述称 83 个）与按分析方法组织的 Skills，覆盖 A 股、港股、美股、日股、韩股、台股。功能包括行情查询、财报核对、选股筛选、反向 DCF、策略回测、组合风险测算等；基础行情无需 API Key。通过 Pi Agent、Hermes、OpenClaw、DeepSeek Harness 安装，Claude Desktop、Cursor 等经 MCP 接入；另提供独立 CLI 与 dsh/Pi Roam 侧栏仪表盘。各市场数据口径不同，行情可能延迟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 A/HK/US/JP/KR/TW 六市场的行情、财报、筛选与回测工具
- 支持 Pi、Hermes、OpenClaw、DeepSeek Harness 及任意 MCP 客户端
- 查基础行情无需申请 API Key
- 提供独立 CLI：终端运行 Python 命令读取 JSON 输出

## 适用场景

- 让 AI 助手复核自选股财报变化并列出数据来源
- 按市值、PE 等条件筛选 A 股并按营收增速排序
- 用 RSI 等策略对个股做带费用的回测并与买入持有比较
- 在 dsh 仪表盘跟踪自选股行情与基本面对比

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: 找出自选股里值得关注的变化，核对证据，复查当初关注一家公司的理由。支持 Pi、Hermes、OpenClaw 和 DeepSeek Harness。Claude Desktop、Cursor 和 WorkBuddy 可以通过 MCP
> L17: |你在用|安装|详细说明|
> L86: - 83 个工具 · 按用途查找工具名和功能说明。支持产业链成本传导与跨市场历史溢价。

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 102 --> 127
    line [104, 106, 109, 110, 111, 112, 113, 114, 116, 118, 120, 121, 122, 123, 124, 125, 125]
```

2026-11-29 104 → 2026-12-28 125（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `1bf409de0ddb` · [字段定义](../../DATASET.md)*
