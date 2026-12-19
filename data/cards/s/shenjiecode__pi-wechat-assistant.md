# shenjiecode/pi-wechat-assistant

⭐ 27 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/shenjiecode/pi-wechat-assistant) · [官网](https://www.npmjs.com/package/pi-wechat-assistant) · 个人维护 · 中文 README

**微信接入运行中的 pi 会话：远程发任务收回复传文件**

pi 编码 agent 的微信扩展：将手机微信连接到正在运行的 pi 会话，支持从微信发送文本提示、语音转写、图片和文件，接收 AI 回复与项目文件；提供桌面输入与 AI 回复的镜像同步、运行完成摘要通知、会话在多个 pi 会话间的交接、被微信拒收回复的持久化重放队列。通过 `pi install` 安装，要求 pi ≥ 1.2.0 及已配置好的模型；仅接受绑定的微信用户，需保持电脑与 pi 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从微信发送提示、语音转写、图片与文件并接收回复
- 可选的桌面输入与 AI 回复镜像到微信
- 会话交接与远程 /new 开启新对话
- 被拒收（ret=-2）的回复持久化排队、跨重启重放

## 适用场景

- 出门时用手机远程给 pi 下达编码任务并收结果
- 在微信里接收项目文件与代码回复
- 把运行中的 pi 会话从一台机器交接后继续在微信对话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: A WeChat extension for pi: send tasks, read replies, and exchange files with a running pi session from your phone.
> L32: Requires pi **≥ 1.2.0** (`@earendil-works/pi-coding-agent`) with the Node.js version it requires, and a working pi 
> L37: pi install npm:pi-wechat-assistant

## 星数曲线

```mermaid
xychart-beta
    title "shenjiecode/pi-wechat-assistant 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-19"]
    y-axis "stars" 21 --> 28
    line [22, 23, 24, 26, 27, 27]
```

2026-11-20 22 → 2026-12-19 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `168cf41eb2f6` · [字段定义](../../DATASET.md)*
