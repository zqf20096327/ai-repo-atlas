# joranemla/reverse-api-engineer

⭐ 688 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/joranemla/reverse-api-engineer) · [官网](https://joranemla.github.io/reverse-api-engineer/) · 个人维护

**为开发者从网站流量生成类型化 API 客户端的 CLI 工具**

以 Python CLI 形式提供的逆向 API 客户端生成工具：加载目标页面并观察网络流量，从真实请求中推断端点、参数与认证方式，输出 Python 或 TypeScript 的类型化客户端代码，并处理分页、令牌与错误结构，避免基于 DOM 的抓取。安装方式为 git clone 源码后本地运行，支持自托管。README 标注 MIT 许可，另有 Telegram 群提供的免费 beta 渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载页面并监听网络流量，从真实请求推断端点、参数与认证
- 生成 Python / TypeScript 类型化客户端代码
- 处理分页、令牌与错误结构
- 本地运行，支持自托管

## 适用场景

- 为没有官方 API 的网站生成类型化客户端
- 替代脆弱的 DOM 抓取脚本
- 快速接入某站点的真实端点做数据获取

## 场景标签

`代码生成` `网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: - Loads a page and watches the network traffic
> L22: - Emits a typed client (Python / TS) — no brittle DOM scraping

## 星数曲线

```mermaid
xychart-beta
    title "joranemla/reverse-api-engineer 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 687 --> 689
    line [688, 688]
```

2026-12-26 688 → 2026-12-27 688（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d0cfc2ff2743` · [字段定义](../../DATASET.md)*
