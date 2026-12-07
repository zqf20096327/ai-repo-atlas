# Mars-Sea/dsh-commandcode-provider

⭐ 501 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**为 dsh 接入 Command Code 模型的插件：目录、配额与多账号**

非官方的 DeepSeek Harness（dsh）LLM provider 插件，从 pi-commandcode-provider 移植。通过 `dsh plugin add` 注册 `commandcode` provider 路由，提供实时模型目录（含 plan 档位、FREE 标记、峰谷时段、图像支持与上下文窗口标注）、多账号轮换与专属模型路由、用量仪表盘 `/commandcode`、会话成本估算、web search 工具转发、推理力度与图像输入支持。需要用户自有 Command Code 账号与 API key，非 Command Code 官方出品。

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

- 一条 dsh plugin 命令安装 provider 路由与实时模型目录
- 多账号轮换：额度用尽自动切换，可固定偏好账号或指定专属模型
- 浏览器授权登录，key 存入本地凭据存储
- 支持可选 ZDR 路由（x-cmd-zdr: 1），默认关闭

## 适用场景

- 在 dsh 中以自有 Command Code 订阅调用多档位模型
- 多个订阅账号间自动轮换以避免单账号限额中断
- 在终端 UI 的 /settings 页配置 API key 与模型可见性

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 427 --> 507
    line [433, 465, 473, 474, 477, 482, 483, 486, 487, 488, 489, 490, 491, 494, 495, 497, 496, 499, 501, 501]
```

2026-11-07 433 → 2026-12-07 501（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `71e0b78a53d5` · [字段定义](../../DATASET.md)*
