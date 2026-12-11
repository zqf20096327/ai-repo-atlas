# nottelabs/notte

⭐ 2,105 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/nottelabs/notte) · [官网](https://console.notte.cc) · 组织维护

**给 AI agent 和自动化脚本提供可靠浏览器的基础设施平台**

Notte 提供 Python SDK 与 CLI，让 AI agent 和脚本驱动浏览器会话：本地模式基于 Playwright，将页面转为可操作观察与 markdown；云端托管模式内置反检测、CAPTCHA 求解、代理与录制，并经 CDP 兼容 Playwright/Puppeteer/Selenium。结构化抓取可将页面交给 LLM 提取器（需 pip install 'notte[llm]' 并配置 OpenRouter 或 OpenAI 兼容端点）。还提供函数部署（按需/定时/API 触发）、凭据保管库、数字身份（独立邮箱与 2FA）。1.10 起移除了内置 agent 循环与本地函数执行。许可证为 SSPL-1.0。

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

- 本地与云端浏览器会话共用同一套 API，云端内置反检测、CAPTCHA 求解与代理
- 每个云端会话暴露 CDP 端点，可直接接入现有 Playwright/Puppeteer/Selenium 代码
- 函数部署：Python 自动化按需、定时或以 API 端点方式运行
- 凭据保管库与数字身份（独立邮箱、电话与自动 2FA）

## 适用场景

- 让编码 agent 通过 MCP 获得一个云浏览器来操作网页
- 从任意页面抓取 markdown 或 Pydantic 结构化数据
- 把浏览器自动化脚本部署为定时任务或 API
- 在自动化中管理登录凭据而代码不接触明文密码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Browser infrastructure for AI agents and web automation
> L17: Notte gives AI agents and scripts a reliable browser. Drive cloud browser sessions with built-in stealth, CAPTCHA s
> L31: - **Local browser sessions** → A Playwright-based browser that turns pages into actionable observations and clean m

## 星数曲线

```mermaid
xychart-beta
    title "nottelabs/notte 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2055 --> 2109
    line [2059, 2061, 2062, 2061, 2065, 2066, 2069, 2071, 2070, 2074, 2077, 2080, 2081, 2082, 2088, 2091, 2095, 2098, 2099, 2102, 2105, 2105]
```

2026-11-12 2,059 → 2026-12-11 2,105（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `633388c1784a` · [字段定义](../../DATASET.md)*
