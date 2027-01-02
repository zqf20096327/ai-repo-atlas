# bitcoinaustria/kassiber

⭐ 17 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bitcoinaustria/kassiber) · [官网](https://kassiber.app) · 组织维护

**本地优先的比特币记账与税务报告桌面/CLI 工具**

Kassiber 面向个人、企业与协会提供比特币记账：导入或同步钱包与交易所交易，支持转账审查、缺失凭证追踪，生成交割组合、税务与资金来源报告。以单个 Rust 二进制提供桌面应用、CLI 与 MCP server 三种形态；内置本地税务引擎（奥地利规则为主，多国规则为预览），支持只读连接、加密备份与 WebAssembly 扩展 SDK。README 标注 Alpha 阶段，提示可能存在记账或税务输出错误。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制同时服务 CLI、桌面守护进程与 MCP server
- 只读 watch-only 模式，不签名不广播支付
- 本地税务引擎含奥地利 Alt/Neu 规则与 E 1kv 导出，另有多国预览规则
- 本地 WebAssembly 扩展 SDK 与加密备份/恢复

## 适用场景

- 为个人或协会记录比特币与 Lightning 交易并生成税务报告
- 从交易所只读 API 同步交易并做转账凭证审查
- 离线环境下自托管管理财务记录并生成资金来源报告

## 场景标签

 · 领域:金融/记账工具

## 证据(README 行号)

> L3: Local-first Bitcoin accounting for individuals, businesses, and associations.
> L34: - An optional AI assistant using local or explicitly authorized remote providers.

## 星数曲线

```mermaid
xychart-beta
    title "bitcoinaustria/kassiber 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-10 13 → 2027-01-02 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `34d45ab6b8e9` · [字段定义](../../DATASET.md)*
