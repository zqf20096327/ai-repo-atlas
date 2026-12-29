# pscly/dsh-api

⭐ 14 · JavaScript · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/pscly/dsh-api) · [官网](https://www.npmjs.com/package/dsh-apis) · 个人维护 · 中文 README

**DSH 插件：一次登录把 New API 中转站接入为本地模型入口**

作为 DSH 宿主的插件运行：用 New API 站点账号密码登录一次，即自动通过 `/api/token/:id/key` 签发明文令牌、从 `/api/pricing` 推导模型价格与上下文窗口并同步进选择器。控制台聚合额度（按站点货币显示）、近 14 天用量、充值入口与七项链路诊断。控制面用 15 分钟 JWT + 30 天刷新 cookie 自动续期。要求 New API v1.0.0+、DSH 0.2.2-rc.1 至 0.3.0、Node ≥22；密码不落盘，令牌存 DSH 凭据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次登录完成令牌签发、模型目录/价格同步、额度与用量面板
- 从 /api/pricing 的 model_ratio/completion_ratio/tags 推导价格与上下文窗口
- 七项自检诊断与真实连通性探测（max_tokens=1 请求）
- 密码单次使用不落盘，令牌存 DSH 凭据库（0600，按 profile 隔离）

## 适用场景

- 在 DSH 中接入 New API 中转站而不用手动建令牌、抄模型列表
- 在一个面板里核对额度、用量与充值，不用开网页对账
- 排查中转站接入失败的原因（登录/令牌/密钥/额度/连通性分项检查）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # dsh-api · AI 网关
> L8: 把任意 OpenAI 兼容中转站变成 **DeepSeek Harness 的原生模型入口**。
> L74: |New API 服务端|**v1.0.0 及以上**（控制面用 Bearer JWT + 刷新 cookie）。更早的 cookie + `New-Api-User` 版本不支持|

## 星数曲线

```mermaid
xychart-beta
    title "pscly/dsh-api 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 5 --> 18
    line [6, 11, 12, 13, 16, 17, 15, 16, 15, 14, 14]
```

2026-12-13 6 → 2026-12-29 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `81b481e98c59` · [字段定义](../../DATASET.md)*
