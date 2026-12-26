# dinggi5/budu

⭐ 3 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/dinggi5/budu) · [官网](https://dinggi5.github.io/budu/demo/) · 组织维护

**为航运物流从业者与 AI 代理提供支出管控的 Solana 钱包**

面向釜山港航运物流实务人员的非托管桌面钱包（macOS/Windows 安装包，Tauri 开发）。核心机制：AI 代理通过 x402 标准按次支付 USDC 采购港口数据，钱包与通信进程（budu-mcp）分离，私钥不出设备；支持 AI 预算委托书、单笔限额、Squads v4 链上金库支出上限、支付前模拟校验与 ERP 凭证导出（더존/QuickBooks/CargoWise）。提供釜山港数据网关 budu-port 与网页支付验证页，含 562 项自动化测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 通过 x402 标准按次支付 USDC，支持 Antigravity、Claude Code、Codex 等接入
- 钱包与通信进程分离，私钥不出设备，支付前组装重验与余额模拟
- Squads v4 链上金库支出上限，超限/篡改自动阻断
- 提供网页端支付验证页（9 项核查、机密附件解密）

## 适用场景

- 让 AI 代理代为采购港口/气象数据，同时控制预算与审批
- 中小航运公司为 AI 数据采购留存审计凭证与 ERP 传票
- 通过链上金库为每个 AI 代理设定支出上限

## 场景标签

 · 领域:区块链/航运物流支付基础设施

## 证据(README 行号)

> L43: 부두는 해운·물류 실무자가 **AI 에이전트에게 데이터 구매를 맡기면서도 예산·승인·회계 증빙을 직접 통제**하는 솔라나 비수탁 데스크톱 지갑입니다. 결제는 AI가 `x402` 표준으로 건당 소액의 USDC
> L67: 1. 부두 앱 «AI 연결»에서 Antigravity, Claude Code, Codex 등을 연결하고 AI별 예산(위임장)을 서명합니다.
> L69: 3. 중계 프로세스(`budu-mcp`)가 결제 조건을 넘기면 지갑(`Budu.app`)이 한도·위임장·설정 변조 여부를 확인한 뒤 승인 창을 띄웁니다.

## 星数曲线

```mermaid
xychart-beta
    title "dinggi5/budu 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8d56c16a4016` · [字段定义](../../DATASET.md)*
