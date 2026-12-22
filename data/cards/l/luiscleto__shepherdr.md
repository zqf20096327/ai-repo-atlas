# luiscleto/shepherdr

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/luiscleto/shepherdr) · 个人维护

**手机端网页控制台：监控并操控本地 coding agent**

Herdr 的手机友好 Web 界面，运行在本机、通过私有 HTTPS（如 Tailscale Serve）从手机查看与控制本地工作区、终端与 agent。提供 agent 状态查看、终端输出读取与按键发送、向运行中的 agent 发送文件、双向工单（回答 agent 提问、下发任务）、浏览器通知、passkey 免账号登录。需 Herdr 0.9.0+ 本地运行，通知为尽力而为且无历史记录，macOS 构建未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 状态监控（working/blocked/idle/done/error）与终端直接控制
- 支持 Claude Code、Codex、Gemini 等多个 agent 的快捷键/斜杠命令与自定义固定项
- 双向工单：agent 请求决策，用户回答并注入 agent 终端
- passkey 信任设备登录，默认仅回环监听不暴露公网

## 适用场景

- 出门在外用手机查看并接管本地 coding agent
- agent 被阻塞或完成时收到浏览器通知并一键打开终端
- agent 在沙箱内通过 shepherdr share 发送产出文件供预览下载

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Shepherdr lets you check and control your local Herdr workspaces, terminals, and agents from your phone. It runs on
> L22: - **Direct terminal control** — Read output, send text or shortcuts, and give a running agent files as local paths.
> L26: - **Two-way tickets** — Answer agent questions, give agents tasks, and group tickets into projects (`shepherdr tick

## 星数曲线

```mermaid
xychart-beta
    title "luiscleto/shepherdr 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-12-07", "2026-12-22"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-23 24 → 2026-12-22 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9168cca8334a` · [字段定义](../../DATASET.md)*
