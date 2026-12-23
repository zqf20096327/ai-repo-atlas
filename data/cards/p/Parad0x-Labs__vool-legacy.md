# Parad0x-Labs/vool-legacy

⭐ 15 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Parad0x-Labs/vool-legacy) · [官网](https://parad0x-labs.github.io/vool-legacy/) · 组织维护

**本地优先的个人 AI 代理运行时：记忆、工具与签名凭证**

Parad0x Labs 开发的本地优先个人代理：读取项目、编辑文件、运行测试、检索网络，并将事实与决策跨会话保存为可读文件。默认使用本地模型（自动为硬件挑选免费私有模型，可发现 LM Studio / llama.cpp 服务器），也可自带云模型密钥。每次工具调用记录签名凭证、可离线校验；提供工作区范围、审批模式与消费限额控制权限，支持 Telegram/Discord/Android Companion 交互。本仓库为 Legacy 架构，v0.8.1-beta 为最终发布版，开发已转向 VOOL 1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次工具调用生成签名凭证，可离线验证与篡改检测
- 本地模型默认运行，自动发现 LM Studio / llama.cpp 本地服务器
- 跨会话记忆以可读文件保存，并可供本机编码代理只读检索
- 17 种语言界面，macOS/Linux/Android 提供安装包，Windows 源码安装

## 适用场景

- 在本机跑一个不依赖云密钥的个人助理来处理文件与代码任务
- 让代理读取自己的 PDF 与文档并带引用回答问题
- 要求代理的每个操作都有可核验记录的隐私敏感用户
- 通过手机或 Telegram/Discord 远程与家中电脑上的代理对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L25: **VOOL is a local-first personal agent from Parad0x Labs.** It reads your projects, edits files, runs tests, resear
> L113:  Your models A free private model picked for your computer, the models you already run in LM Studio or llama.cpp, 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eb6dc84952b8` · [字段定义](../../DATASET.md)*
