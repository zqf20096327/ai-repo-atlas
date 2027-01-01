# easyeda/eext-run-api-gateway

⭐ 171 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/easyeda/eext-run-api-gateway) · 组织维护 · 中文 README

**嘉立创EDA专业版的 MCP 桥接网关，让 AI 编程工具操作 EDA 工程**

以 EasyEDA Pro 扩展（.eext）加本地桥接服务的形式，把嘉立创EDA专业版暴露为一组 `eda_*` MCP 工具，供 Trae、Codex、Claude Code 等支持 MCP 的 AI 编程工具读取和修改 EDA 工程。覆盖工程创建、库检索、PCB/原理图编辑、DRC 校验、BOM/Gerber 导出与下单入口。V2 版本默认 MCP（HTTP，内嵌浏览器回退 WebSocket），另提供 CLI 模式；服务只监听 127.0.0.1，靠 Bearer 令牌与配对码鉴权，不做写操作审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 11 个语义 MCP 工具，覆盖工程、库、PCB、原理图、校验、导出、下单
- 支持 MCP HTTP / stdio 转发 / CLI 三种接入方式，可由 Agent 自动安装配置
- 多窗口支持：按 clientId / 工程名指定目标 EDA 窗口，任务排队不误投
- 服务单监听 127.0.0.1，Bearer 令牌 + 配对码鉴权，浏览器版自动回退 WebSocket

## 适用场景

- 在 Claude Code / Cursor 里用自然语言移动元件、跑 DRC、导出 BOM
- 批量检索立创元件库并绑定封装与 3D 模型
- 让 AI 代理自动完成 PCB 布局调整与布线
- AI 直接提交 PCB / SMT 下单流程获取链接

## 场景标签

 · 领域:EDA/电子设计自动化工具链

## 证据(README 行号)

> L1: # Run API Gateway
> L174: ## 手动接入方式
> L220: |工具|说明|

## 星数曲线

```mermaid
xychart-beta
    title "easyeda/eext-run-api-gateway 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 136 --> 174
    line [139, 140, 142, 145, 147, 150, 151, 152, 156, 157, 158, 159, 160, 161, 163, 168, 170, 171]
```

2026-12-03 139 → 2027-01-01 171（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `86e261b52995` · [字段定义](../../DATASET.md)*
