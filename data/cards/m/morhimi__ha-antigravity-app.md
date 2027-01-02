# morhimi/ha-antigravity-app

⭐ 11 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/morhimi/ha-antigravity-app) · 个人维护

**在 Home Assistant 内 24/7 运行 Antigravity CLI 与 Gemini 的插件**

Home Assistant OS/Supervised 环境的 Add-on，将 Google Antigravity CLI（agy）与 Gemini 以常驻服务方式运行：提供 :8120 本地 REST API 供自动化调用 Gemini 生成多模态分析（摄像头快照、门铃视频、音频、JSON 结构化输出），通过 MCP 服务器为模型接入 HA 实体与自动化上下文，并经 s6-overlay 托管远程控制守护进程。依赖用户的 Google Antigravity/AI 订阅完成 OAuth 登录；支持 amd64 与 aarch64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 REST API（:8120/api/generate）支持 /media 多模态文件路径、json_schema 结构化输出与 async 事件回调
- 自动配置 MCP 连接 Home Assistant 实体、自动化与设备状态
- agy remote-control 守护进程由 s6-overlay 托管，可从浏览器/移动端远程控制
- /data 持久化 OAuth 令牌、会话记录与工具，跨重启与升级保留

## 适用场景

- 自动化中把门铃/摄像头片段发给 Gemini 并推送结构化描述
- 通过 antigravity.google.com 远程让 Agent 修改 configuration.yaml、查日志
- 用持久化 SSH 密钥让 Agent 管理路由器与本地服务器

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L13: Run **Google Antigravity CLI (`agy`)** and **Google Gemini (Pro / Flash)** 24/7 natively inside **Home Assistant OS
> L20:  Trigger **Google Gemini** directly from Home Assistant automations (`rest_command` with `response_variable`) using

## 星数曲线

```mermaid
xychart-beta
    title "morhimi/ha-antigravity-app 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 10, 11, 11]
```

2026-12-04 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5d0ce2f27e94` · [字段定义](../../DATASET.md)*
