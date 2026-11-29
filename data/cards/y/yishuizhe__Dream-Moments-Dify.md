# yishuizhe/Dream-Moments-Dify

⭐ 57 · Python · NOASSERTION · 推送 2026-10-30 · [GitHub](https://github.com/yishuizhe/Dream-Moments-Dify) · 个人维护 · 中文 README

**基于微信 4 的 Dify 集成情感陪伴聊天机器人**

基于 KouriChat/My-Dream-Moments 的 Windows 微信 4 私聊与群聊机器人，通过 UI 自动化与本机微信数据库收发消息，调用 OpenAI-compatible API 或 Dify Chat API 生成角色化回复。支持多线路自动切换与熔断、按成员隔离的本地 SQLite 记忆与遗忘曲线、群聊总结、情绪 GIF、梗图表情包，以及通过 Operit 或自研安卓端控制手机。需 Python 3.10+ 与已登录微信客户端，桌面须保持解锁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 AI 线路自动切换：限流/超时切换、60 秒熔断
- 按成员隔离的本地记忆与遗忘曲线排序
- 群聊 @/昵称/引用三种触发方式与 ChatSummary 总结插件
- 微信控制安卓手机（Operit 桥接与自研 NanaPhone 端）

## 适用场景

- 在微信私聊中与角色化 AI 伴侣对话
- 在群里 @ 机器人问答或总结群聊记录
- 通过微信让 AI 查询并操作自己的安卓手机

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: 基于 **My-Dream-Moments / KouriChat** 的 Windows 微信 4 私人聊天机器人实验项目。
> L17: - **多 AI 线路**：主线路加 3 条 OpenAI-compatible 备用线路，支持限流/超时自动切换、60 秒熔断和上下文同步；也可切换到 Dify Chat API。
> L122: 2. `AI_PROVIDER`：

## 星数曲线

```mermaid
xychart-beta
    title "yishuizhe/Dream-Moments-Dify 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-29"]
    y-axis "stars" 54 --> 58
    line [55, 56, 55, 56, 57, 57]
```

2026-10-27 55 → 2026-11-29 57（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ae922cdc6aa0` · [字段定义](../../DATASET.md)*
