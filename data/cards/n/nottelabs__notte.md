# nottelabs/notte

⭐ 2,146 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/nottelabs/notte) · [官网](https://console.notte.cc) · 组织维护

**给 AI agent 提供浏览器基础设施与网页自动化平台**

Notte 提供 Playwright 框架、云端隐身浏览器与 serverless 函数：本地会话将页面转为可操作观察与 Markdown，云端会话内置 CAPTCHA 处理、代理与反检测；自动化可部署为 API、定时任务或 CLI/MCP 驱动。本地会话无需 API key；结构化抓取与自然语言操作需安装 LLM 提取器并配置 OpenRouter key。许可证为 SSPL-1.0；1.10 版本移除了旧版 agent 循环与 workflows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地/云端浏览器会话共用同一 API，云端内置 CAPTCHA 处理、代理与反检测
- 页面转为可操作观察、Markdown 与 Pydantic 结构化数据抓取
- Functions 将 Python 自动化部署为按需调用、定时任务或 API 端点
- 凭证保管库与数字身份（含邮箱/电话/2FA）管理

## 适用场景

- 让 coding agent 通过 MCP 获得云端浏览器会话
- 从网页提取结构化数据
- 把浏览器自动化脚本部署为 API 或定时任务
- 用保管库管理自动化所需登录凭证

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Browser infrastructure for AI agents and web automation
> L17: Notte gives AI agents and scripts a reliable browser. Drive cloud browser sessions with built-in stealth, CAPTCHA s
> L24: |Notte MCP|Give your coding agent a cloud browser|

## 星数曲线

```mermaid
xychart-beta
    title "nottelabs/notte 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2063 --> 2153
    line [2070, 2074, 2077, 2080, 2081, 2082, 2088, 2091, 2095, 2098, 2099, 2102, 2105, 2114, 2116, 2118, 2126, 2129, 2134, 2139, 2140, 2141, 2144, 2146]
```

2026-11-24 2,070 → 2026-12-23 2,146（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `408f8d44b3fd` · [字段定义](../../DATASET.md)*
