# xuejinwei97/tianji-ziwei-skill

⭐ 6 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/xuejinwei97/tianji-ziwei-skill) · [官网](https://tianji-ziwei-a26.pages.dev) · 个人维护 · 中文 README

**给 AI Agent 提供确定性紫微斗数排盘与阳宅 64 卦计算的 MCP/Skill**

TypeScript 编写的紫微斗数三层叠宫排盘与《天纪》阳宅 64 卦起卦工具，以 CLI、SDK、远程 Streamable HTTP MCP Server、A2A 端点、零依赖 STDIO MCP Server 与 SKILL.md Agent Skill 多种形态分发。核心为纯确定性计算，不调用 LLM，针对 LLM 直接排盘常见的历法换年、早晚子时、1986–1991 夏令时、星曜亮度与三层叠宫五类错误内置校正逻辑。另提供免鉴权公开 JSON API、SVG 挂件与多语言在线网页工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零安装远程 MCP 端点（443 端口 HTTPS，无鉴权，暴露 3 个只读工具）
- 纯确定性计算零 LLM 调用，内置正月初一换年、早晚子区分与夏令时校正
- 本命×大限×流年三层叠宫 JSON 输出与《全书》校订星曜亮度表
- 免鉴权公开 JSON API、OpenAPI 3.1 规范与 SVG/Notion 挂件

## 适用场景

- 让 Claude Code/Cursor 等 Agent 通过 MCP 直接调用排盘工具
- 在自有 Agent 或工作流中以 TypeScript SDK 调用排盘计算
- 为个人主页或 Notion 嵌入每日干支 SVG 徽章与流年查询组件
- 通过浏览器直接使用多语言在线排盘与 64 卦查询工具

## 场景标签

 · 领域:传统文化/命理计算工具

## 证据(README 行号)

> L15: 面向 AI Agent 与开发者的**确定性紫微斗数三层叠宫排盘 + 《天纪》阳宅 64 卦起卦** TypeScript CLI、SDK、**443 端口零安装远程 Streamable HTTP MCP Server**、**
> L41: 无需安装 Node.js、无需克隆仓库、免 API Key、免登录，直接填入标准 443 端口 HTTPS Streamable HTTP 端点即可接入（零 LLM 纯确定性计算，暴露 `analyze_ziwei_chart`、
> L213: 或作为 TypeScript SDK 在你自己的 Agent / MCP / 工作流中直接调用：

## 星数曲线

```mermaid
xychart-beta
    title "xuejinwei97/tianji-ziwei-skill 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-31 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `47b59bb346eb` · [字段定义](../../DATASET.md)*
