# aartiq/nowaikit

⭐ 21 · TypeScript · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/aartiq/nowaikit) · [官网](https://nowaikit.com) · 组织维护

**把 Claude/ChatGPT 等 AI 接入 ServiceNow 的 MCP 服务器**

面向使用 ServiceNow 的团队，以 MCP 服务器形式提供 581 个工具，覆盖 ITSM、ITOM、CMDB、HRSD、CSM、Flow Designer、脚本与门户等域，支持自然语言查询与自动化操作。通过向导式 setup 完成实例连接与 AI 客户端配置，提供 stdio/SSE/HTTP 多传输、A2A 协议对接实例内 AI agent、按角色划分的工具包（14 种 persona）与按需工具发现以降低 token 占用。默认只读，写操作需显式开启；以 npm 全局包分发，要求 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 550+ 工具覆盖 ITSM/ITOM/CMDB/HRSD/CSM 等 14 类角色包
- 多传输支持：stdio、SSE、HTTP，并可经 A2A 与实例内 AI agent 通信
- search_tools 按需发现工具与 lean 模式，控制上下文占用
- 默认只读，写/脚本/CMDB 修改均为 opt-in 权限层级

## 适用场景

- 用自然语言查询工单、变更与 CMDB 健康状态
- 让 AI 客户端代为执行 ATF 测试或创建业务规则
- 按角色（itsm/admin/developer 等）给不同团队暴露最小工具集
- 零日漏洞与 KEV 响应的跨 CVE 追踪与合规检查

## 场景标签

`AI 助手` `工作流自动化` `网络安全` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Connect Claude, ChatGPT, Gemini, Cursor, Copilot, or any AI, to ServiceNow.**
> L12: 550+ tools across ITSM, ITOM, CMDB, HRSD, CSM, Flow Designer, scripting & portal. Read, build, query and automate a
> L92: |`WRITE_ENABLED`, `CMDB_WRITE_ENABLED`, `SCRIPTING_ENABLED`, `ATF_ENABLED`, `NOW_ASSIST_ENABLED`|Opt-in permission 

## 星数曲线

```mermaid
xychart-beta
    title "aartiq/nowaikit 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-11-21 18 → 2026-12-20 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0f04c70c1a67` · [字段定义](../../DATASET.md)*
