# xcisxc29/dsh-qq-plugin

⭐ 47 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/xcisxc29/dsh-qq-plugin) · 个人维护 · 中文 README

**通过 QQ 在手机上远程操控本机 DSH agent 的插件**

DSH（DeepSeek Harness）桌面应用的 QQ 通道插件：把 QQ 消息转为 DSH 提示词并把回复送回 QQ，支持图片/文件/语音双向传输、一个 QQ 会话管理多个 DSH 对话（/new、/list、/switch、/model 等命令与自然语言切换）、在手机上应答 agent 的权限确认与选择题、notify_qq 主动推送与定时任务。走腾讯官方 QQ bot 平台扫码绑定，无需公网 IP、反向代理或第三方协议客户端；依赖 DSH 桌面应用 0.3.0-rc.2 及以上，插件本身只做通道，不重实现宿主已有功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机 QQ 与本机 DSH agent 双向消息与附件传输
- 扫码即完成 bot 注册，无需 AppID/AppSecret、公网 IP 或反向代理
- 一个 QQ 聊天管理多个 DSH 会话，支持命令与自然语言切换
- 手机端应答权限提示、切换模型与推理等级、主动推送与定时任务

## 适用场景

- 外出时用手机查看并继续电脑上运行的 agent 任务
- 让 agent 找到电脑里的文件直接发到手机
- 离开电脑前安排定时任务并在完成后收到 QQ 通知

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Drive the DeepSeek Harness agent on this computer from your phone, in QQ.
> L50:  reimplement what DSH already has; it is only the channel.
> L13: **Runs on the current DSH desktop app** — developed and tested against DSH `0.3.0-rc.2`.

## 星数曲线

```mermaid
xychart-beta
    title "xcisxc29/dsh-qq-plugin 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-18"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 47, 48, 47, 47]
```

2026-11-19 46 → 2026-12-18 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a64db09f967a` · [字段定义](../../DATASET.md)*
