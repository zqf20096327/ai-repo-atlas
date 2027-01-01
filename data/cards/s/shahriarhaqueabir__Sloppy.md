# shahriarhaqueabir/Sloppy

⭐ 3 · PowerShell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/shahriarhaqueabir/Sloppy) · [官网](https://shahriarhaqueabir.github.io/Sloppy/) · 个人维护

**本地桌面 LLM 伴侣，可接管 OpenCode 会话**

Windows 桌面动画伴侣应用，内置 llama.cpp + Gemma 模型的本地大脑：聊天、查找/读取指定文件、检查系统状态、长期记忆，可选本地 Whisper 语音听与说。双层设计：Tier 1 完全本地离线、结构上只读（无写入/删除/shell 工具）；Tier 2 连接用户已装的 OpenCode 服务执行编辑、运行命令、搜索等操作，每个工具调用以卡片形式要求 Allow once 或 Reject。提供安装包、PowerShell 一行命令与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Tier 1 内置 llama.cpp + Gemma-4-E2B Q4_0 本地推理，127.0.0.1 回环，可离线
- Tier 2 连接 OpenCode 会话，工具调用逐次以 Allow once/Reject 卡片审批
- 本地 Whisper 语音转录与语音回复（opt-in），/remember 长期记忆
- 无账号、无遥测，安装器对模型权重做 SHA-256 校验

## 适用场景

- 在桌面上养一个本地优先、可语音交互的 AI 伴侣
- 让动画形象实时可视呈现 OpenCode agent 的运行状态
- 本地只读查阅、总结、朗读文件内容
- 为 OpenCode 工具调用提供逐次审批的桌面入口

## 场景标签

`Agent 记忆` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L7: Sloppy sits on your desktop as a small animated creature that thinks locally: it chats, searches and reads the files
> L53: |Runs|Bundled llama.cpp + **Gemma-4-E2B Q4_0** on loopback (`127.0.0.1:18080`)|Your existing OpenCode service on lo
> L36: - **Private by default.** No account, no telemetry. Tier 1 runs locally; nothing leaves your PC unless you choose a

## 星数曲线

```mermaid
xychart-beta
    title "shahriarhaqueabir/Sloppy 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b4f5cfb417b5` · [字段定义](../../DATASET.md)*
