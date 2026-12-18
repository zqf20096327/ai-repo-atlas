# youbewow/workmom

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/youbewow/workmom) · 个人维护 · 中文 README

**给 WorkBuddy 用户做的本地多协议反代网关，管理账号与模型切换**

面向 Windows 的本地 Python 工具集，把 WorkBuddy 桌面客户端拆成「账号」与「模型」两个独立维度管理：提供监听 127.0.0.1:18793 的本地反向代理，同时支持 OpenAI Chat、Anthropic Messages、OpenAI Responses 三种协议；具备无感切号、无感 OAuth 登录、每日积分签到、限流自动换号与模型级降级，配 Tkinter 总控面板与计划任务自愈守护。运行前提是本机装有已登录的 WorkBuddy 客户端并开放 CDP 调试端口；上游接口变动会导致调用失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地反代同时暴露 OpenAI Chat / Anthropic Messages / OpenAI Responses 三种协议
- 账号与模型解耦：切号不改模型，切模型不动账号
- 6004/429 限流自动换号，按 fallback_models 顺序降级
- 计划任务自愈守护，每 5 分钟体检反代与面板进程

## 适用场景

- 让 Claude Code、Codex CLI 等 agent 把 base_url 指向本地网关使用客户端额度
- 多账号轮换规避单号限流，客户端全程无感
- 每日自动为全部账号领取积分并查看积分到期分布

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: - **反代**：`http://127.0.0.1:18793`，OpenAI 兼容，给 Marvis 等客户端当上游
> L14: - 对外只暴露一个本机回环地址 `http://127.0.0.1:18793`，同时说三种协议（OpenAI Chat / Anthropic Messages / OpenAI Responses）；
> L183: |`server.py`|反代（默认 listen `127.0.0.1:18793`），经 CDP 复用客户端登录态转发到上游|

## 星数曲线

```mermaid
xychart-beta
    title "youbewow/workmom 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f49f2f00a08c` · [字段定义](../../DATASET.md)*
