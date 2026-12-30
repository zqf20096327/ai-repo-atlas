# Mars-Sea/dsh-commandcode-provider

⭐ 529 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Mars-Sea/dsh-commandcode-provider) · [官网](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) · 个人维护 · 中文 README

**为 dsh 接入 Command Code 模型的 provider 插件**

非官方的 DeepSeek Harness（dsh）LLM provider 插件，由 pi-commandcode-provider 移植而来，为 dsh 用户提供 Command Code 模型接入：一条 `dsh plugin add` 命令注册 `commandcode` provider 路由并附带实时模型目录。功能包括多账号轮换（额度用尽自动切换）、浏览器登录获取密钥、套餐/额度面板、会话成本估算、零保留路由（ZDR）、推理力度与图像输入、web search 工具接入。需要用户自备 Command Code 账号与 API key，dsh 版本须在列出的已测试版本范围内，Node.js 须 ≥24.9。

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

- 单条 dsh plugin 命令安装，附实时模型目录与套餐/免费标记注解
- 多账号自动轮换与偏好账号固定
- 浏览器登录流与本地凭据存储
- /commandcode 用量面板与会话成本估算

## 适用场景

- 在 dsh Web/终端界面中使用 Command Code 订阅的模型
- 多个 Command Code 账号之间自动轮换额度
- 查看各账号配额、用量与成本明细

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unofficial DeepSeek Harness LLM provider plugin for **Command Code**, ported from pi-commandcode-provider (MIT).
> L31: - **Plugin bundle** — one `dsh plugin add` installs a `commandcode` provider route with the live model catalog.
> L40: - **Web search** — the dsh `web_search` tool is served by Command Code (`/v1/web-search`) with the same key and end

## 星数曲线

```mermaid
xychart-beta
    title "Mars-Sea/dsh-commandcode-provider 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 491 --> 532
    line [494, 495, 497, 496, 499, 501, 502, 504, 505, 506, 511, 514, 515, 519, 521, 518, 519, 520, 522, 525, 527, 529]
```

2026-12-01 494 → 2026-12-30 529（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `bbbc2ec1d38b` · [字段定义](../../DATASET.md)*
