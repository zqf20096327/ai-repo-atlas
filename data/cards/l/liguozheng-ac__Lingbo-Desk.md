# liguozheng-ac/Lingbo-Desk

⭐ 218 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/liguozheng-ac/Lingbo-Desk) · 个人维护 · 中文 README

**Windows 语音桌面助手：边说话边让后台 Agent 干活**

面向 Windows x64 的语音助手应用，提供中/日/英实时对话、Live2D 形象口型跟随与后台任务执行。核心机制：本地 Node.js 网关路由请求，独立 worker 运行工具循环，团队任务经 AionCore 与 ACP 适配器委派给 Codex 与 DeepSeek Harness 执行器；文件写入经审批流程，交付时校验文件哈希、非空输出与读写记录。聊天路由到 DeepSeek 或本地 Ollama；桌面端为独立构建，需自行获取 Live2D Cubism Core。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 中/日/英三语语音输入与播放打断，后台任务不中断
- 文件写入需审批，交付时校验哈希与非空输出
- 聊天可路由 DeepSeek 云端或本地 Ollama 模型
- Live2D 形象随音频电平做口型运动

## 适用场景

- 语音提问的同时让后台 Agent 处理文件与网页任务
- 生成报价对比报告并逐项核对文件改动
- 导入受信任的 Live2D 模型做桌面语音伴侣
- 把文本任务串行委派给两个 Agent 做起草与复核

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: **Lingbo is a Windows voice assistant for working with AI agents.** Ask a question or interrupt a reply while Codex
> L97: The desktop manages listening, playback and interruption. The gateway routes requests and owns task state. A separa
> L55: - **Choose your setup.** Route chat to DeepSeek or a local Ollama model. Import and version Skills, enable or disab

## 星数曲线

```mermaid
xychart-beta
    title "liguozheng-ac/Lingbo-Desk 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 216 --> 219
    line [217, 218, 218]
```

2026-11-23 217 → 2026-12-22 218（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3db732a6407e` · [字段定义](../../DATASET.md)*
