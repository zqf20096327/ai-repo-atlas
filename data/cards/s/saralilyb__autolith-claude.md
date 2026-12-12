# saralilyb/autolith-claude

⭐ 5 · Common Lisp · ISC · 推送 2026-11-30 · [GitHub](https://github.com/saralilyb/autolith-claude) · 个人维护

**为 Autolith 接入 Claude 订阅的 provider 包**

Autolith 的两个 provider 模块：meridian 将 Anthropic Messages 请求发往本地 Meridian 代理，经由 Claude Agent SDK 走已登录订阅，复用 Autolith 的 Anthropic 客户端仅替换传输层；claude-code 以 stream-json 方式驱动已登录的 claude CLI，通过 in-process MCP server 提供工具、管理会话与提示缓存、限制并发进程数（默认 4）并处理限流与计费错误。模型与账户信息由 (models) 和 (auth) 读取。安装方式为在 init.lisp 中用 asdf 加载 ASD 与系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- meridian provider 经本地代理走 Claude 订阅，零按 token 计费
- claude-code provider 通过 MCP server 复用 Autolith 自有工具
- 会话续用与提示缓存管理（--resume-session-at、announcements 缓存）
- 并发上限、限流窗口报告与付费超额策略（notify/stop/allow）

## 适用场景

- 让 Autolith 用已登录的 Claude 订阅而非 API key 运行
- 通过 Meridian 代理在本地转发 Anthropic Messages 请求
- 配置 SearXNG/Firecrawl 自托管后端补足 web.run 搜索

## 场景标签

 · 领域:LLM 基础设施/接入

## 证据(README 行号)

> L3: Claude subscription providers for Autolith.
> L40: The =claude-code= provider needs no proxy. Each request runs the logged-in

## 星数曲线

```mermaid
xychart-beta
    title "saralilyb/autolith-claude 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-02 5 → 2026-12-12 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `878f65adaa44` · [字段定义](../../DATASET.md)*
