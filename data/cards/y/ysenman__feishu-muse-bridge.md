# ysenman/feishu-muse-bridge

⭐ 36 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ysenman/feishu-muse-bridge) · 个人维护 · 中文 README

**把飞书机器人接入 Muse：聊天读文件写文档管任务**

通过飞书长连接接收消息、存入本地 SQLite 队列，按 5 秒轮询唤醒 Muse 的 hook，回复经 queue_api 回写飞书。除聊天外支持收发文件、读取 PDF 与图片帧、写云文档与多维表格、创建任务与提醒、群管理、语音消息发送。内置心跳检测、断线自动重启网关、24 小时消息补发、按 message_id 去重与失败重试。仅支持飞书中国版，回复为异步（通常 1 分钟内），收到的语音不可理解、视频无音频。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网关+SQLite 队列+本地 queue_api 的异步消息管线
- 断线自愈：心跳检测、自动重启、24 小时消息补发
- 读 PDF/图片/视频帧并摘要回答，生成图片/语音/文档回传飞书
- 一个 prompt 文件注册多脚本，Muse 自主选择调用工具

## 适用场景

- 在飞书里 @机器人 让 Muse 总结 PDF 和图片
- 让 Muse 把 Markdown 报告写成飞书云文档并分享链接
- 对话式创建飞书任务、提醒、群组和公告
- 让 Muse 读写多维表格整理资料

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L64: This project only moves messages and calls Feishu APIs. The thinking is done by Muse. Feishu provides the entry poi
> L99: 1. `gateway.py` receives messages over the Feishu long connection and stores them in a local SQLite database.
> L100: 2. Muse's hook checks the queue every 5 seconds and wakes a worker when there is a new message.

## 星数曲线

```mermaid
xychart-beta
    title "ysenman/feishu-muse-bridge 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 36
    line [20, 21, 25, 26, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-12-09 20 → 2027-01-02 35（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ef7ff1b990d3` · [字段定义](../../DATASET.md)*
