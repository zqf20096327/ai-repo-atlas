# CL0UD6LOCK/open-skydive-for-windows

⭐ 6 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/CL0UD6LOCK/open-skydive-for-windows) · 个人维护 · 中文 README

**用语音/文字指挥 AI 第二光标操作 Windows 桌面的 Computer Use agent**

面向 Windows 11 的开源 Computer Use agent：用户以语音或文字下达任务，可见的第二光标在桌面应用中执行点击、输入与键盘操作，可暂停修改计划或按 Esc 接管。模型负责识别目标，本地在无模型调用的情况下跟踪并点击。模型接入支持 DeepSeek、OpenAI、OpenAI 兼容网关及 Ollama/LM Studio 本地模型；凭据在本地加密保存。提供 x64 MSI 安装包（未签名，需核对 SHA-256），源码需 PowerShell 7 与 .NET 10 SDK 构建；截图默认发送给所选 provider。与 Skydive 无隶属关系，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可见的第二光标执行桌面操作，可暂停改计划或 Esc 接管
- 目标识别由模型完成，本地跟踪点击，每次点击不需模型调用
- 支持 DeepSeek、OpenAI、OpenAI 兼容网关与 Ollama/LM Studio 本地模型
- 本地凭据加密保存，自动更新校验 SHA-256

## 适用场景

- 用语音或文字让 AI 代为操作 Windows 应用完成任务
- 在游戏或测试场景中自动完成点击与按键序列
- 通过本地模型在离线/私有环境下运行桌面自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Type or speak a task. Watch a second cursor work across your Windows apps.**
> L5:  An independent, open-source Computer Use agent inspired by Skydive.
> L64: |Provider|Windows environment variable|Default model · override|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e9c739991311` · [字段定义](../../DATASET.md)*
