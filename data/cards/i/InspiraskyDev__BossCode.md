# InspiraskyDev/BossCode

⭐ 3 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/InspiraskyDev/BossCode) · [官网](https://inspirasky.com) · 组织维护 · 中文 README

**给开发者的开源多智能体 vibe-coding 工具**

inspirasky 出品的多智能体编码工具：领队模型读取需求、拆分计划、按专长分派任务、抽查并验收，多个低价 worker 模型并行执行。领队与 worker 可为任意 API 模型、本地模型或用户已有的 ChatGPT/Claude 订阅账号（通过本地 MCP server 接入，无需 API key）。全插件化架构：工具、模型提供方、worker、委托协议均可作为插件替换或热重载。提供 Windows 安装包与 CLI；CLI 需 Node.js 22.18+，macOS/Linux 打包已配置但未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lead + workers 多智能体协作：计划审批、按专长路由、并行执行与验收/返工循环
- 支持用自有 ChatGPT/Claude 订阅账号驱动，多账号配额自动切换
- 全插件化：核心 agent 循环、权限检查、上下文压缩、任务路由均可被插件替换
- 每回合 git checkpoint，支持按回合查看与撤销

## 适用场景

- 把大需求拆成计划，多模型并行完成代码任务
- 复用已有的 ChatGPT/Claude 订阅而不用单独买 API key
- 多账号配额轮换与自动故障切换下长时间跑编码任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An open-source, plugin-first, multi-agent vibe-coding tool.** One strong "lead" agent plans, splits the work, dele
> L51: - **Any model you like**: Anthropic (official SDK) and OpenAI-compatible APIs (DeepSeek, Qwen, Grok, Hunyuan, Kimi,

## 星数曲线

```mermaid
xychart-beta
    title "InspiraskyDev/BossCode 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `18ba0ce377fa` · [字段定义](../../DATASET.md)*
