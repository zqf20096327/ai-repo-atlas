# ysenman/feishu-muse-bridge

⭐ 30 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ysenman/feishu-muse-bridge) · 个人维护 · 中文 README

**把 Muse AI 助手接入飞书机器人的桥接网关**

用 Python 编写的飞书与 Muse 之间的异步队列桥：gateway.py 经飞书长连接收消息存入本地 SQLite，Muse 的 hook 每 5 秒轮询队列唤醒 worker，回复经本机 queue_api.py 发回飞书。除聊天外支持收发文件、PDF/图片识别交给 Muse、语音消息发送、云文档与多维表格读写、任务提醒、群管理；带心跳检测、看门狗自动重启、私聊 60 分钟消息回补、按 message_id 去重与分块续发等可靠性机制。仅支持飞书国内版，回复延迟一般在 1 分钟内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 异步队列 + Muse hook 轮询，含认领/重试/断点续发
- 心跳检测与看门狗 hook，断线自动重启并回补私聊 60 分钟消息
- 收发文件、PDF 识别、语音消息、云文档/多维表格/任务等飞书能力
- systemd 托管脚本与 check_scopes.py 权限自查

## 适用场景

- 在飞书里私聊或 @ 机器人获得 Muse 的回复
- 让机器人识别收到的 PDF 和图片内容
- 通过机器人写云文档、操作多维表格、建任务提醒
- 管理群公告、建群拉人等群聊操作

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: 把飞书机器人接到 Muse 上，在飞书里私聊或 @ 机器人，由 Muse 回复
> L40: 1. `gateway.py` 通过飞书长连接收到消息，存进本地 SQLite。
> L41: 2. Muse 的 hook 每 5 秒查一次队列，有新消息就唤醒一个 worker。

## 星数曲线

```mermaid
xychart-beta
    title "ysenman/feishu-muse-bridge 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 19 --> 31
    line [20, 21, 25, 26, 29, 30, 30]
```

2026-12-09 20 → 2026-12-19 30（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9d2024ca9e8b` · [字段定义](../../DATASET.md)*
