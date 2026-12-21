# hulibuld/dsh-get-it-for-free

⭐ 37 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/hulibuld/dsh-get-it-for-free) · [官网](https://www.npmjs.com/package/dsh-get-it-for-free) · 个人维护 · 中文 README

**把十几个免费/签到型模型账号渠道接入 DeepSeek Harness 的插件**

以 DSH（DeepSeek Harness）插件形式分发：用户用自己的账号登录华为云 CodeArts、腾讯 CodeBuddy/WorkBuddy、Qoder、TRAE、Raccoon、Loomy、豆包、DevEco Code 等渠道，插件管理每日签到、账号池与模型目录探测，把各渠道模型以普通 provider 注册进模型选择器，并提供 OpenAI 兼容的本地网关入口（127.0.0.1:8326）。纯本地运行，凭据写在本机数据目录，无遥测。要求 Node 22.19+/24+ 与 DSH 0.3.0-rc.1 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 13+ 免费渠道的登录、签到与账号池管理
- 每日定时探测并同步各渠道可用模型目录，快照对比新增/下线
- 本机 OpenAI 兼容 API 网关（/v1/models、/v1/chat/completions、/v1/responses）
- 支持 CodeBuddy CLI 与 Antigravity CLI（agy）两条 CLI 通道

## 适用场景

- 用已有免费账号在各渠道领取积分并集中管理模型
- 通过一个 OpenAI 兼容本地端点让任意客户端调用多个渠道模型
- 自动化每日签到与模型目录刷新，减少手动维护

## 场景标签

`模型网关` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把免费、签到型的大模型账号渠道接进 DeepSeek。设置里登录账号、每日签到、同步可用模型池，模型以普通 provider 出现在模型选择器里。
> L5: 纯本地运行，没有遥测，不发任何回连请求。账号凭据只写在本机 `~/.dsh/get-it-for-free/`。
> L16: 要 Node `^22.19.0 || >=24.0.0`，DSH `0.3.0-rc.1` 及以上。

## 星数曲线

```mermaid
xychart-beta
    title "hulibuld/dsh-get-it-for-free 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12 --> 39
    line [14, 18, 19, 21, 23, 24, 25, 26, 27, 30, 31, 33, 35, 36, 37]
```

2026-11-22 14 → 2026-12-21 37（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `451864e79a94` · [字段定义](../../DATASET.md)*
