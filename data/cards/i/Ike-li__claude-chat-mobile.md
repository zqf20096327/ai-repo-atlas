# Ike-li/claude-chat-mobile

⭐ 58 · JavaScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Ike-li/claude-chat-mobile) · [官网](https://ccm.osolee.cc.cd/) · 个人维护 · 中文 README

**手机端自托管网页，远程驱动本机 Claude Code CLI**

自托管的移动端 Web 控制面：通过 Claude Agent SDK 连接本机 claude CLI，沿用同一份 CLAUDE.md、MCP、skills、登录与权限规则，在手机上新建/续接会话、审批工具调用、回答提问、查看文件改动与后台任务，推送锁屏通知。支持第三方网关、API key、Bedrock/Vertex 等任意 claude CLI 配置。需 Node ≥ 20 与本机可用的 claude CLI，单用户设计，无数据库与多租户；同一会话同一时刻仅允许一个驾驶端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 Agent SDK 驱动本机 claude CLI，复用现有配置与权限规则
- 手机端工具审批卡、提问应答、锁屏推送（审批/提问/后台任务完成）
- 会话列表覆盖已连接文件夹内全部历史会话，可搜索、续接、分叉
- 设备准入审批、AUTH_TOKEN 强制鉴权、WORKDIRS 范围限制

## 适用场景

- 离开电脑时在手机上继续推进本机 Claude Code 会话
- 在外通过手机批准工具调用，避免任务卡在审批处
- 将中转/第三方网关配置的 claude CLI 接入远程控制
- 要求会话记录与审计留在本机的自托管场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L32: * **手机上驱动的就是你电脑上那个 claude。** 通过 Agent SDK 驱动本机的 `claude` CLI，同一份 CLAUDE.md、MCP、skills、登录和权限规则。目标是终端里能做的事，手机上都能做。
> L104: 手机 PWA / 浏览器 ↕ Socket.io ↕ CCM Server（本机） ↕ Claude Agent SDK ↕ 本机 claude CLI

## 星数曲线

```mermaid
xychart-beta
    title "Ike-li/claude-chat-mobile 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-30", "2026-12-03", "2026-12-06"]
    y-axis "stars" 45 --> 59
    line [46, 54, 55, 56, 57, 58, 58]
```

2026-11-06 46 → 2026-12-06 58（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6ffa05d1d291` · [字段定义](../../DATASET.md)*
