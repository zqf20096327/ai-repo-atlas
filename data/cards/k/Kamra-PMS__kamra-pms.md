# Kamra-PMS/kamra-pms

⭐ 140 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Kamra-PMS/kamra-pms) · [官网](https://kamrapms.com) · 组织维护

**开源酒店 PMS：前台/账务/POS 全流程，支持 AI 经 MCP 操作前台**

基于 Frappe 框架的免费开源酒店物业管理系统（Apache-2.0），覆盖前台入住、房态图、客账与税费、夜审、客房清洁、餐厅 POS、宴会、营收报表、自有预订页与渠道管理适配器（Channex/STAAH/AioSell），并内置多国税务合规模块。AI 机制：内置 Kamra Agent 助手与 178 个 MCP 工具，Claude、ChatGPT 等 MCP 客户端可与员工同权限执行前台操作，所有调用走同一受治理函数并记录 Activity Log。安装支持 Frappe Cloud、Docker 或 Bench。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 178 个 MCP 工具供 Claude/ChatGPT 等 MCP 客户端按员工权限操作前台
- 560+ REST 端点；预订引擎、渠道管理适配器与多国税务包内置
- AI 报价/税费由 Kamra 定价代码计算，速率护栏拒绝越界数值
- 每个 PR 运行 Semgrep 安全规则与酒店流程测试套件

## 适用场景

- 酒店/度假村/别墅替换按房收费的商业 PMS 并自持数据
- 通过 Claude 或 ChatGPT 代为办理入住、收款等前台操作
- 从 eZee、Cloudbeds 等 PMS 以 CSV 预设导入预订并保留渠道管理器
- 印度/中东/中国等多国税务合规场景按国家包配置

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L32: Kamra is that PMS. It is open source under Apache-2.0, so every feature is in the free app: no editions, no locked 
> L97: **AI and MCP**
> L109: - **Kamra Agent** is built in and on by default. Bring your own key from OpenAI, Gemini, Groq, OpenRouter, Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "Kamra-PMS/kamra-pms 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 101 --> 143
    line [104, 106, 107, 110, 112, 114, 115, 116, 117, 118, 119, 121, 124, 126, 128, 131, 135, 137, 138, 139, 140]
```

2026-11-19 104 → 2026-12-18 140（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1637da83b6d6` · [字段定义](../../DATASET.md)*
