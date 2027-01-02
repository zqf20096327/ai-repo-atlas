# GrandpaEJ/Agent-EJ

⭐ 13 · C · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/GrandpaEJ/Agent-EJ) · 个人维护

**纯 C11 的 AI agent 与免 Java Android 逆向工具套件**

以纯 C11 编写、静态链接为单一二进制的工具：一半是自主 AI agent（动态技能引擎、RAG 持久记忆、多会话隔离、Telegram 守护模式），另一半是从零实现的 APK 逆向流水线，覆盖 DEX⇄Smali 反汇编/汇编、AXML/ARSC 解码与重编译、zipalign、v1/v2/v3 签名与校验，无需 Java/JDK/apktool。附 MT 风格文件/应用管理工具与 sigkill 签名校验绕过功能，并以 `tool <name>` CLI 或 LLM 可调用函数形式暴露。AI 部分为可选：APK 工具可不经 AI 直接使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 免 Java 的 APK 完整流水线：decode→edit→rebuild→sign 单二进制完成
- 动态技能引擎：放入 JSON schema 与脚本即可运行时注册新工具，无需重编译
- sigkill 提供 stub/pkg/call/const 等多种签名校验绕过模式
- 释放版二进制约 601 KiB，decode_apk 峰值 RSS 约 20–27 MB

## 适用场景

- 在无 JVM 的服务器、Docker 容器或 Termux 手机上解码与重建 APK
- 把 APK 处理工具接入 CI 流水线或自主 agent 工作流
- 重建并重签 APK 后绕过应用自身签名校验
- 通过 Telegram 机器人托管长期运行的 agent 会话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L23: **Agent-EJ** is an autonomous AI agent *and* a from-scratch Android reverse-engineering suite, both written in pure
> L109: ### Use the APK/DEX tools directly — no AI required
> L76: ### Autonomous AI Orchestration

## 星数曲线

```mermaid
xychart-beta
    title "GrandpaEJ/Agent-EJ 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-19 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `7250004b99f0` · [字段定义](../../DATASET.md)*
