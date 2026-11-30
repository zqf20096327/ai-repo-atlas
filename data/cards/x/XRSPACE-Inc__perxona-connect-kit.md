# XRSPACE-Inc/perxona-connect-kit

⭐ 73 · JavaScript · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/XRSPACE-Inc/perxona-connect-kit) · [官网](https://connect.perxona.ai) · 组织维护 · 中文 README

**给 Web 应用加可对话 3D AI 头像的 SDK 与示例库**

提供 Perxona Connect SDK 的示例与工具：核心是 `<sv-presenter>` web component，接入 Perxona 聊天机器人或自选 LLM 后调用 present()，即可让 3D VRM 头像带口型同步、情绪与动作朗读回复；支持 Electron、Chrome 扩展等场景。使用 secret/publishable 双密钥鉴权，连接 Perxona Connect API 做头像解析与语音合成。附带 Express 示例、VRM 上传工具、Studio 配置界面；账号采用免费计划起步的订阅与积分计费。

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

- `<sv-presenter>` web component，一次集成支持浏览器、Electron、Chrome 扩展
- 口型同步、情绪与动作的语音播报，支持自有 .vrm 头像上传
- 双密钥架构：secret 留在服务器，publishable 用于浏览器端直接调用 Connect API
- 可通过 LLM_API_KEY 跳过 Perxona 聊天机器人，接入自有 LLM

## 适用场景

- 给客服或接待型 AI 助手加上会说活的 3D 头像
- 做面试练习、销售演练、语言学习的对话陪练界面
- 用自有 .vrm 文件打造 VTuber 式品牌角色
- 在酒店、诊所、门店部署数字人向导

## 场景标签

`聊天机器人` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L40: A text box is anonymous. A face is a brand. Perxona Connect Kit is the fastest way to put one on your AI: drop the
> L41: `<sv-presenter>` web component into any page, connect it to a Perxona chatbot or to the LLM you already use, and ca
> L121: const reply = await yourAgent(userMessage); // OpenAI, Claude, LangChain, your own backend…

## 星数曲线

```mermaid
xychart-beta
    title "XRSPACE-Inc/perxona-connect-kit 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-18", "2026-11-29", "2026-11-30"]
    y-axis "stars" 65 --> 74
    line [67, 68, 69, 66, 70, 71, 72, 73, 73]
```

2026-10-28 67 → 2026-11-30 73（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `88c337057a7f` · [字段定义](../../DATASET.md)*
