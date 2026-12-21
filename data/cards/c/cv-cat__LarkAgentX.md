# cv-cat/LarkAgentX

⭐ 413 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/cv-cat/LarkAgentX) · [官网](https://larkagentx.cvcat.site) · 个人维护 · 中文 README

**让飞书账号直连本地 coding agent 的消息桥**

LarkAgentX 通过飞书网页版内部协议（来自 OpenFeiShuApis）登录用户自己的飞书/Lark 账号，将收到的消息转发给本机已安装的 Claude Code 或 Codex 处理，回复以原账号发出，无需创建飞书机器人。提供 Web 控制台（聊天记录、账号、回复方式、触发规则管理）与 CLI（登录/监听/发送）。agent 以免确认模式运行，可执行任意命令，仅建议对信任的会话开启；采用 PolyForm Noncommercial 许可，禁止商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫码登录个人飞书/Lark 账号收发消息，无需配置机器人
- 消息转交本机 Claude Code 或 Codex，每会话独立上下文
- 支持多账号同时在线，数据存储于本地 ~/.larkx/
- 提供 lark web 控制台与 auth/listen/send 命令行

## 适用场景

- 在飞书里直接指挥本地 coding agent 干活
- 多飞书账号统一接入一个 agent 网关
- 不用申请机器人应用即可让 AI 回复消息

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: LarkAgentX 让你的飞书账号直连本地的 coding agent。扫码登录后，收到的消息交给本机的 Claude Code 或 Codex 处理，回复以你的账号发出。无需配置飞书机器人，飞书和 Lark 都支持。
> L48: - **接本地的 agent。** Claude Code 或 Codex 都行，每个会话有自己的上下文。
> L34: 本机需要装好 Claude Code 或 Codex。扫码用飞书 App 里的「扫一扫」。

## 星数曲线

```mermaid
xychart-beta
    title "cv-cat/LarkAgentX 星数(近 20 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 327 --> 420
    line [334, 336, 345, 349, 355, 356, 361, 364, 365, 371, 379, 388, 389, 390, 395, 398, 404, 411, 412, 413]
```

2026-11-22 334 → 2026-12-21 413（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `37584cd3ffe7` · [字段定义](../../DATASET.md)*
