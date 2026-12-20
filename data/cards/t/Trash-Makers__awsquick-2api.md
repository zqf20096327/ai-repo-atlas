# Trash-Makers/awsquick-2api

⭐ 22 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Trash-Makers/awsquick-2api) · 个人维护 · 中文 README

**把 AWS Quick 对话转成 OpenAI 兼容接口的本地网关**

awsquick-2api 是一个本地网关，把 AWS Quick（原 Amazon QuickSight）的对话能力转换成标准 OpenAI Chat Completions 协议，客户端用任意 OpenAI SDK 通过 base_url 接入。网关提供多账号轮询、失败退避、额度熔断、qk_ 前缀密钥分发与成本账本；配套 Flask 控制台八页面统一管理，数据本地存储。另含可选注册机（半自动/手动邮箱池/全自动框架），需自备收信配置。运行需 Python 3.10+ 与 Node.js 18+，默认只监听 127.0.0.1。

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

- OpenAI 兼容端点 /v1/models 与 /v1/chat/completions，支持流式
- 多账号轮询、401/403/429/5xx 自动切号、额度熔断
- 密钥分发、成本账本（按小时/模型/账号汇总）
- 通过 custom_prompt 指令通道模拟 OpenAI tools 协议

## 适用场景

- 让只支持 OpenAI 协议的客户端接入 AWS Quick 对话能力
- 多账号池化管理额度并按密钥分发给团队成员
- 记录每次调用的 tokens 与成本做用量核算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: `awsquick-2api` 是一个本地网关。它把 AWS Quick（原 Amazon QuickSight）的对话能力，转换成标准的 OpenAI Chat Completions 协议：
> L25: - **OpenAI 兼容**：`/v1/models`、`/v1/chat/completions`，支持流式
> L46: │ 你的应用      │ ───────────────▶ │  网关 :3426      │

## 星数曲线

```mermaid
xychart-beta
    title "Trash-Makers/awsquick-2api 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20"]
    y-axis "stars" 9 --> 23
    line [10, 17, 18, 19, 20, 21, 22, 22]
```

2026-11-25 10 → 2026-12-20 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `169dce7bf75d` · [字段定义](../../DATASET.md)*
