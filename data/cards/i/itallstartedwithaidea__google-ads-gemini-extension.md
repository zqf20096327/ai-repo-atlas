# itallstartedwithaidea/google-ads-gemini-extension

⭐ 10 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/itallstartedwithaidea/google-ads-gemini-extension) · [官网](https://itallstartedwithaidea.com/work/advertising-hub/) · 个人维护

**给广告投放者的 Gemini CLI 扩展：终端对话式管理 Google Ads**

作为 Gemini CLI 的扩展运行，通过 MCP server 提供对 Google Ads API 的终端访问：28 个自定义 API 动作、6 个子代理，支持账户列举、广告系列提问、浪费花费查找、账户审计与优化建议等自然语言操作。提供两条认证通道：本地 API 凭证（.env + google-ads.yaml）与浏览器登录（/google-ads:login），可多身份并存与切换；会话 ID 存于操作系统钥匙串，Google 令牌加密存于远端。安装依赖 Node.js 与 Gemini CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个自定义 Google Ads API 动作与 6 个子代理
- 双认证通道：本地 API 凭证与浏览器 OAuth 登录，可并存合并
- 多身份登录与 /google-ads:switch 零重新认证切换
- 会话 ID 存 OS 钥匙串，令牌不落盘

## 适用场景

- 用自然语言查询广告系列表现
- 查找浪费花费的搜索词并获取优化建议
- 对 MCC 账户做健康检查与审计

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # Google Ads Agent — Gemini CLI Extension
> L3: A Gemini CLI extension that gives you **live Google Ads API access** from your terminal. Ask questions about your ca

## 星数曲线

```mermaid
xychart-beta
    title "itallstartedwithaidea/google-ads-gemini-extension 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `27ff91863590` · [字段定义](../../DATASET.md)*
