# xrzhai/dsh-plugin-wechat

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/xrzhai/dsh-plugin-wechat) · 个人维护 · 中文 README

**把 DeepSeek Harness 接入微信的远程遥控插件**

dsh-plugin-wechat 是 DeepSeek Harness（DSH）的微信插件：通过扫码绑定微信后，用户可在手机微信里与电脑上的 DSH 继续上下文聊天、派活；DSH 可在后台召唤子智能体并行执行任务并把结果与文件推回微信，还支持通过自然语言跨会话查看、指挥和停止电脑上其他 DSH 会话。安装依赖 Git、Node ≥ 22.13.0 与 pnpm，需完整重启 DSH 生效；基于 panqing0313/dsh-plugin-weixin 与 Tencent/openclaw-weixin 构建，MIT 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微信扫码绑定后远程与 DSH 聊天、派活、收文件
- 后台召唤子智能体并行执行任务并推送结果
- 自然语言跨会话查看/指挥/停止其他 DSH 会话
- /new、/send、/compact 等口令直接秒回且不消耗模型 Token

## 适用场景

- 离开电脑时用微信给 DSH 派活并收结果
- 在外面查看并遥控电脑上正在跑的 DSH 会话
- 把电脑里的文件通过微信发给自己

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: 离开电脑时，直接用手机微信跟电脑上的 **DeepSeek Harness（DSH）** 像老朋友一样闲聊、派活、指挥后台 Agent：
> L14: - **谈笑间指挥一堆 Agent 干重活**：遇到费时间的活，你只管在微信里动嘴交代，大肥鱼会在电脑后台召唤子智能体（Subagents）并行查资料、写代码、改文档；跑完出结果自动推回你微信，需要电脑里的文件说句话就能直接发给你

## 星数曲线

```mermaid
xychart-beta
    title "xrzhai/dsh-plugin-wechat 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `308c5ac0ef8c` · [字段定义](../../DATASET.md)*
