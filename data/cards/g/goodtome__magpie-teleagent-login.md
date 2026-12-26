# goodtome/magpie-teleagent-login

⭐ 6 · JavaScript · NOASSERTION · 推送 2026-11-15 · [GitHub](https://github.com/goodtome/magpie-teleagent-login) · 个人维护 · 中文 README

**把天翼 TeleAgent 5 个模型接入 magpie/OpenCode 的登录插件**

一个 magpie（OpenCode v1 provider）插件，将 teleagent/* 系列 5 个模型注册进模型列表；登录、两步 HMAC-SHA256 签名、设备身份派生、token 续期、积分读取与每日签到都在插件内完成，无需桌面客户端和 API Key。提供浏览器登录（临时 profile + CDP 读 cookie）、手动粘贴 token、补门户 cookie 三种登录方式。协议来自逆向，上游无公开文档；上游风控敏感，README 给出并发/限速/熔断默认参数与故障排查表。MIT，Node ≥ 20。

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

- 内置三种登录方式：临时 profile 浏览器登录、手动粘贴 token、补门户 cookie
- 按上游协议现签两步 HMAC-SHA256，自动处理 token 续期与思考档位削档
- 积分余额/到期/套餐显示与可选每日签到（幂等），附带只读工具 points
- 出站仅限 agent.teleai.com.cn 一个 origin，域名校验防降级与仿冒

## 适用场景

- 在 magpie / OpenCode 中直接调用天翼星辰的 5 个模型
- 不装桌面客户端、不申请 API Key 地使用 TeleAgent 账号
- 查看并管理 TeleAgent 积分余额与每日签到

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: 一个 magpie（OpenCode v1 provider）插件。装上之后，`teleagent/*` 这组模型直接出现在模型列表里，
> L3: **把 TeleAgent（天翼 AI 星辰超级智能体）的 5 个模型接进 magpie / OpenCode。**

## 星数曲线

```mermaid
xychart-beta
    title "goodtome/magpie-teleagent-login 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-05 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cc88edfc4bbe` · [字段定义](../../DATASET.md)*
