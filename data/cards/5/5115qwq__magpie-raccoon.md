# 5115qwq/magpie-raccoon

⭐ 4 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/5115qwq/magpie-raccoon) · [官网](https://5115qwq.github.io/) · 个人维护 · 中文 README

**把商汤小浣熊接入 Magpie/OpenCode 的插件：登录、聊天转发与积分管理**

面向使用 Magpie / OpenCode 的用户，将商汤小浣熊（xiaohuanxiong.com）作为模型供应商接入：提供浏览器 OAuth 与手动回调等多种登录方式、Token 自动续期、动态模型目录与思考档位映射、OpenAI 兼容的流式/非流式聊天转发。同时提供真实积分账单回填、30 天积分趋势看板、每日签到自动/手动领取（含阿里云验证码处理）、按账号独立 Cliproxy 出口，以及节流、熔断、重试、SSE 看门狗等请求保护机制。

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

- OpenAI 兼容聊天转发，支持流式、工具调用、推理内容与图片输入
- 真实积分账单回填与 30 天余额趋势看板
- 每日积分自动/手动领取，含验证码二次挑战与隐藏滑块恢复
- 请求节流、熔断、重试、超时与 SSE 看门狗保护链

## 适用场景

- 在 Magpie / OpenCode 中把商汤小浣熊当作模型供应商使用
- 多账号管理积分余额、消耗与签到
- 需要按账号独立代理出口接入该服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 本插件把 **商汤小浣熊（Raccoon，xiaohuanxiong.com）** 接入 Magpie / OpenCode，提供登录与续期、动态模型与思考档位、OpenAI 兼容聊天转发、30 天积分看板与每日真实账单/签到统计、
> L51: - 目录可用时按模型能力展示；Magpie 中只暴露你选定的模型（可通过 `magpie provider models` 查看或增加暴露模型）。
> L65: - 支持流式与非流式聊天、工具调用、推理内容、图片输入等 OpenAI 兼容请求。

## 星数曲线

```mermaid
xychart-beta
    title "5115qwq/magpie-raccoon 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-19 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9b73a020e383` · [字段定义](../../DATASET.md)*
