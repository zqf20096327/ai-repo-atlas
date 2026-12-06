# MisterCatYes/Project-KATBOT

⭐ 4 · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/MisterCatYes/Project-KATBOT) · 个人维护

**给 Discord 服务器主的 Gemini 驱动聊天与服务器管理机器人**

单文件 Python Discord 机器人，接入 Google Gemini API：普通成员可对话、存取记忆（每人最多 20 条事实）、开发票工单；服务器管理工具（频道增删、purge、timeout/kick/ban、角色与 automod 等）仅在代码层面校验 owner 用户 ID 后开放。数据文件以 DATA_KEY 加密落盘，带冷却防刷、审计日志、每日版本检查与备用模型切换。需 Gemini API key、Discord bot token 与 owner 用户 ID，提供 setup.py 交互式配置脚本与启动脚本，要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 bot.py，含 setup.py 交互式配置并测试两把 key
- owner 专属服务器工具：频道、角色、ban/kick、automod 等在代码层校验权限
- 每人 20 条记忆事实、8 分钟频道上下文，数据文件加密存储
- Gemini 主模型不可用时切换 lite 备用模型，kat status 无 AI 也可应答

## 适用场景

- 给自己的 Discord 服务器配一个可聊天、有记忆的机器人
- 用自然语言让机器人代为执行频道/角色/封禁等管理操作
- 成员可向机器人提问并由它转接 staff 工单

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A discord BOT that runs off an API you can chat to and Mess with
> L7: it remembers little things about people, and can do server tasks (make/delete channels, purge, timeout/kick/ban/unba
> L9: it's built small on purpose - one file, way less code than most bots, so it's easier to read and mess with. the ai i

## 星数曲线

```mermaid
xychart-beta
    title "MisterCatYes/Project-KATBOT 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-06 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2be96af744b1` · [字段定义](../../DATASET.md)*
