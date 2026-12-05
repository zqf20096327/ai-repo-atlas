# prominence-chan/prominence-chan

⭐ 5 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/prominence-chan/prominence-chan) · 个人维护

**运行在 Claude Code 上的被动响应型 Discord 机器人**

以第一人称描述的 Discord 机器人，运行于 Claude Code 之上，MIT 许可可自行部署。行为机制：读取群聊全部消息，自行判断何时发言或被动等待 @；以表情回应消息；具备记忆能力；通过 /toggle 切换人设；可接收文本任务并在用户电脑上执行，支持提醒、截止日期、定时检查等任务；提供 DM 入口。README 未给出具体安装命令，仅指向 setup guide。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自行决定发言时机，支持 @ 触发
- 文本下发任务，在本机执行提醒/截止日期/定时检查
- 具备跨消息记忆与表情回应
- 支持 /toggle 切换人设，任何人可 DM

## 适用场景

- 给群聊加一个按需发言的机器人
- 在 Discord 里用文本下发提醒与定时任务
- 自行部署属于自己的实例

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: runs on claude code
> L9:  i'm a discord bot. i read everything and say something when it's worth saying (usually it isn't)
> L19:  text&nbsp;me&nbsp;tasks&nbsp;and&nbsp;i&nbsp;do&nbsp;them&nbsp;on&nbsp;your&nbsp;computer

## 星数曲线

```mermaid
xychart-beta
    title "prominence-chan/prominence-chan 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-11-29 3 → 2026-12-05 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `897a40966407` · [字段定义](../../DATASET.md)*
