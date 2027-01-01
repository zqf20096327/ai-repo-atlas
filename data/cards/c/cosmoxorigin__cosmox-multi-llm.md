# cosmoxorigin/cosmox-multi-llm

⭐ 11 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cosmoxorigin/cosmox-multi-llm) · [官网](https://cosmoxorigin.github.io/cosmox-multi-llm/) · 个人维护

**Windows 桌面 LLM API 网关：一键接入多提供商并路由请求**

面向 Windows 的本地工作区，集聊天界面与本地 API 网关于一体。用户录入各提供商 API key 后，可让外部编码客户端通过 OpenAI 兼容端点共用同一网关，支持按优先级/速度/质量等策略自动路由与失败回退，提供请求日志、模型验证、按应用分发 scoped key、托盘状态管理与备份导出。内置 Node.js 运行时，通过 x64 安装包分发；测试连接可能消耗提供商额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个免费提供商、103 个模型的统一网关接入与自动回退路由
- OpenAI 兼容 `/v1` 端点及 Ollama 兼容的 `/api/chat` 等接口
- 为 Codex CLI、Claude Code、Hermes、Antigravity 等客户端一键配置与同步
- 请求日志与模型验证、路由设置加密备份

## 适用场景

- 多个编码客户端共用一套提供商 key 与默认模型
- 按速度/质量/可靠性策略自动路由 LLM 请求
- 在 Studio 中对比不同模型的回答

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: **One Windows workspace for AI chat, coding projects and a local API gateway.**
> L135: 3. For a manually configured OpenAI-compatible client, select its custom endpoint option, use the base URL ending 

## 星数曲线

```mermaid
xychart-beta
    title "cosmoxorigin/cosmox-multi-llm 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-28", "2027-01-01"]
    y-axis "stars" 8 --> 12
    line [9, 10, 11, 11]
```

2026-12-18 9 → 2027-01-01 11（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0cb3be46febf` · [字段定义](../../DATASET.md)*
