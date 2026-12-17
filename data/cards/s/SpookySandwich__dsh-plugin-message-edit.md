# SpookySandwich/dsh-plugin-message-edit

⭐ 37 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/SpookySandwich/dsh-plugin-message-edit) · 个人维护 · 中文 README

**DSH 聊天插件：编辑已发消息并从该处分叉对话**

面向 DSH（DeepSeek Harness）宿主的 cordis 插件，为聊天界面补充消息编辑与对话分支能力：编辑历史提问后以该轮之前的事件为种子创建新会话，形成真实回溯分支；气泡下方显示版本计数，新增「版本」标签页以树状图展示全部分支。提供 ChatGPT/DeepSeek/Claude 三种按钮布局预设、侧栏版本家族合并、自动中止旧分支流式输出、持久事件存储。通过 dsh plugin 命令安装，需 DSH 0.2.x 宿主与对应 Node 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑消息后从该轮真正回溯分叉，分支沿用原对话模型与预设
- 版本树标签页展示轮次级分支图，可平移缩放并点击跳转
- ChatGPT/DeepSeek/Claude 三种按钮布局预设
- 版本关系写入持久事件，重启后完整恢复

## 适用场景

- 修改之前的提问并重新生成回复，而不丢失其余上下文
- 在同一对话中比较不同版本的回答走向
- 侧栏将同一对话的多个分支合并为一个入口管理

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: # dsh-plugin-message-edit
> L63: dsh plugin --profile web add dsh-plugin-message-edit
> L70: DSH 的会话是仅追加的事件日志，本身不支持会话内分支，因此回溯需要另行实现：

## 星数曲线

```mermaid
xychart-beta
    title "SpookySandwich/dsh-plugin-message-edit 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 29 --> 38
    line [30, 31, 32, 33, 34, 35, 36, 37, 37]
```

2026-11-18 30 → 2026-12-17 37（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `1adf78048903` · [字段定义](../../DATASET.md)*
