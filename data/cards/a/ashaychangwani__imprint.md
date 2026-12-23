# ashaychangwani/imprint

⭐ 23 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ashaychangwani/imprint) · [官网](https://github.com/ashaychangwani/imprint) · 个人维护

**录制浏览器工作流，编译成 AI agent 可调用的确定性 MCP 工具**

开发者用 `imprint teach` 打开真实浏览器录制工作流（网络请求与 DOM 交互），编译代理将其转换为类型化的 MCP 工具集，运行时由 agent 直接调用，无需在每次执行时用 token 做探索；编译产物优先走 API 工作流，不可行时回退到 DOM playbook。已知登录凭据替换为占位符，cookies/API token 等数据仍对代理可见。提供 `imprint install` 将生成的 MCP 注册到 Claude Desktop、Claude Code、Codex 等客户端；示例含 Google Flights、Southwest 等站点。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次录制编译出确定性 MCP 工具，运行时零 token 探索
- 编译代理可逆向站点 wire format（如 batchexecute），自动生成多工具链
- 支持 Claude Desktop、Claude Code、Codex、Hermes 等 MCP 客户端注册
- 凭据占位符替换与终端问答式登录/MFA 处理

## 适用场景

- 把常用网站操作封装成工具给 AI agent 复用
- 为浏览器自动化流程生成可重放的 MCP 服务
- 在 agent 中查询航班、酒店等实时站点数据

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L41: A browser opens. You drive the workflows and narrate what you're doing. Imprint records every request and interacti
> L90:  A typed MCP tool your agent calls like any other tool. Works with Claude Code, Codex, Claude Desktop, and any MCP 

## 星数曲线

```mermaid
xychart-beta
    title "ashaychangwani/imprint 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 22 --> 25
    line [24, 23, 23]
```

2026-11-24 24 → 2026-12-23 23（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7d530b586bb5` · [字段定义](../../DATASET.md)*
