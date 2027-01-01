# aceHubert/newapi-ai-check-in

⭐ 281 · Python · BSD-2-Clause · 推送 2026-12-17 · [GitHub](https://github.com/aceHubert/newapi-ai-check-in) · [官网](https://anyrouter.top/register?aff=ZXtq) · 个人维护 · 中文 README

**基于 NewAPI 的公益站多账号每日自动签到脚本**

以 GitHub Actions 形式运行的自动签到脚本：通过 cookies、system_access_token、linux.do/GitHub OAuth 或站点账号密码四种方式完成 NewAPI 类站点（内置 7 个 provider）的登录签到，支持多账号配置、每 8 小时定时执行、代理配置与 Camoufox 浏览器模式回退，并提供邮箱、钉钉、飞书、企业微信、Telegram 等 7 种结果通知。配置通过 GitHub Environment Secret 注入，另附本地 HTML 生成器生成配置 JSON。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种登录认证方式：cookies、system_access_token、OAuth（linux.do/GitHub）与站点账号密码
- 多账号配置，支持全局共享 OAuth 账号与自动添加自定义 provider
- 7 种通知渠道（邮箱/钉钉/飞书/企微/PushPlus/Server酱/Telegram）
- API 登录失败自动回退到 Camoufox 浏览器登录，支持无头/有头模式控制

## 适用场景

- 为多个公益站账号设置每日定时签到
- 通过钉钉或 Telegram 接收签到结果通知
- 在 Docker 或青龙面板环境低配运行签到任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # newapi.ai 多账号自动签到
> L3: 用于公益站多账号每日签到。
> L133: - `provider` (可选)：供应商，内置 `anyrouter`、`wong`、`huan666`、`x666`、`kfc`、`elysiver`、`hotaru`默认使用 `anyrouter`

## 星数曲线

```mermaid
xychart-beta
    title "aceHubert/newapi-ai-check-in 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 273 --> 282
    line [274, 275, 274, 275, 276, 277, 278, 279, 280, 281, 281]
```

2026-12-03 274 → 2027-01-01 281（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0c71d941b837` · [字段定义](../../DATASET.md)*
