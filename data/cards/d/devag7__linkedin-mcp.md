# devag7/linkedin-mcp

⭐ 14 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/devag7/linkedin-mcp) · [官网](https://devshipit.com/work/linkedin-mcp/) · 个人维护

**让 Claude/Cursor 等 MCP 客户端读取与操作 LinkedIn 的服务器**

一个 MCP 服务器，通过用户本地已登录的 Chrome 会话调用 LinkedIn 内部 Voyager JSON 接口，将档案、职位、公司、动态与消息以结构化 JSON 返回给 MCP 客户端。提供 24 个工具，读取默认开启，五类写操作需环境变量与确认参数双重开启，并内置每日配额、节奏控制与熔断器等安全层。README 明示该自动化违反 LinkedIn 用户协议、可能导致账号受限。通过 npx 运行，支持 stdio 与本地回环 HTTP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个工具覆盖档案、职位、公司、动态、收件箱读取
- 写操作需 LINKEDIN_ENABLE_WRITES=true 与 confirm:true 双重确认
- 内置每日配额、人速节奏、warmup 与持久化熔断器
- 本地运行，无托管服务，数据经自有浏览器会话获取

## 适用场景

- 在 Claude 或 Cursor 中查询候选人/公司档案做调研
- 让 AI 助手整理收件箱与待处理邀请
- 本地准备职位申请材料并导出跟踪记录

## 场景标签

`网页抓取` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### Let Claude, Cursor or any MCP client read LinkedIn and, if you allow it, act on it, through your own logged-in b
> L84: The server opens a persistent Chrome profile with Patchright and makes Voyager requests from the
> L95: 24 registered tools. Native contract version 1 returns structuredContent and identical JSON text, with fetchedAt, s

## 星数曲线

```mermaid
xychart-beta
    title "devag7/linkedin-mcp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-30", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c2eb6c62ec33` · [字段定义](../../DATASET.md)*
