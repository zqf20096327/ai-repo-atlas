# cv-cat/LarkAgentX

⭐ 459 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/cv-cat/LarkAgentX) · [官网](https://larkagentx.cvcat.site) · 个人维护 · 中文 README

**把你的飞书/Lark 账号接入本地 coding agent 收发消息**

LarkAgentX 通过飞书网页版内部协议（来自 OpenFeiShuApis）让用户扫码登录自己的飞书或 Lark 账号，收到的消息转发给本机已安装的 Claude Code、Codex 或 Antigravity CLI 处理，回复以用户本人账号发出，无需创建飞书机器人应用。提供 Web 控制台管理账号、聊天记录、回复方式、agent 绑定与触发规则，数据存于本地 ~/.larkx/。限制：仅限个人非商业用途（PolyForm Noncommercial 许可），为非官方接口，自动收发消息存在账号风控风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需建机器人，直接用个人飞书/Lark 账号扫码登录收发消息
- 接入本机 Claude Code、Codex 或 Antigravity CLI，每个会话独立上下文
- 支持飞书与 Lark 多账号同时在线
- Web 控制台管理账号、聊天记录、agent 与触发规则

## 适用场景

- 用自己的飞书账号远程调用本机 coding agent 处理消息
- 在飞书会话里直接让 Claude Code/Codex 执行编码任务
- 个人非商业场景下同时管理多个飞书/Lark 账号

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: LarkAgentX 让你的飞书账号直连本地的 coding agent。扫码登录后，收到的消息交给本机的 Claude Code、Codex 或 Antigravity CLI (`agy`) 处理，回复以你的账号发出。无需配置
> L48: - **接本地的 agent。** Claude Code、Codex 或 Antigravity CLI (`agy`) 都行，每个会话有自己的上下文。

## 星数曲线

```mermaid
xychart-beta
    title "cv-cat/LarkAgentX 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 346 --> 469
    line [356, 361, 364, 365, 371, 379, 388, 389, 390, 395, 398, 404, 411, 412, 413, 417, 425, 437, 443, 444, 455, 459]
```

2026-12-02 356 → 2027-01-01 459（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `34aec23e323a` · [字段定义](../../DATASET.md)*
