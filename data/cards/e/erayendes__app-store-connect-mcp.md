# erayendes/app-store-connect-mcp

⭐ 76 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/erayendes/app-store-connect-mcp) · [官网](https://npmjs.com/package/@erayendes/asc-mcp) · 个人维护

**让 AI 直接操作 App Store Connect/TestFlight 的 MCP 服务器**

Heimdall 是一个本地运行的 MCP 服务器，基于 Apple 官方 OpenAPI 规范生成 801 个工具（14 个 profile、51 个子 profile），覆盖 App Store Connect API 与 App Store Server API（StoreKit 2）：订阅定价、内购、TestFlight、商店页面、评价分诊、Xcode Cloud 等。写入类操作前需确认，支持只读模式；密钥存于 macOS Keychain，通过 stdio 与本地 AI 应用通信。npm 分发，MIT 许可，附带 doctor 检查与 audit 写日志命令。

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

- 由 Apple OpenAPI 规范生成 801 个工具，14 个 profile 按需加载
- 写入前确认机制（CONFIRM 输入/弹窗）与只读模式
- 本地运行，密钥存 Keychain，stdio 直连无中间网络
- doctor 自检与 audit 写操作审计日志

## 适用场景

- 用自然语言让 AI 汇总差评并起草回复
- 批量调整订阅在各国的定价
- 查看被卡在审核中的构建并做分诊

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: One package for the **App Store Connect API** and the **App Store Server API (StoreKit 2)**, built from Apple's own
> L49:   ai["Your AI app"] -->|"stdio, no network"| h

## 星数曲线

```mermaid
xychart-beta
    title "erayendes/app-store-connect-mcp 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-12", "2027-01-01"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-12-03 75 → 2027-01-01 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `21dcbd34931b` · [字段定义](../../DATASET.md)*
