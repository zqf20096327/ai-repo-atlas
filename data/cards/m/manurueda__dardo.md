# manurueda/dardo

⭐ 158 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/manurueda/dardo) · 个人维护

**语音控制 Mac 的开源屏幕 agent，用你的 Claude/ChatGPT 计划思考**

面向 Mac 用户的语音计算机使用 agent：本地语音模型转写指令，读取屏幕、点击、打字并核验结果。思考引擎默认走用户的 Claude 计划（经 Claude Code），也可配置 ChatGPT 计划、API key 或本地模型。应用本体 32 MB，语音模型 481 MB 下载后本地运行；支持 Live/Background 两种模式、自定义词表、操作历史、离线降级与倒计时取消等安全机制。仅支持 Apple silicon 与 macOS 14+，README 自述仅在一台 M3 Max 上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音转写（Cohere Transcribe Nano，14 语言），语音不上传
- provider 可配置：Claude/ChatGPT 计划、六家 API key、ollama/lmstudio/vllm/自托管模型
- 屏幕截图发送前询问、密码字段不读取、无统计上报的隐私设计
- 提供 agent 自动安装脚本与 doctor 自检命令

## 适用场景

- 用语音让 Mac 回邮件、切标签页、截屏、填表
- 让 agent 代为操作屏幕同时自己用鼠标键盘（Background 模式）
- 用自己的 API key 或本地多模态模型驱动桌面 agent

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Tell your Mac what to do. It looks at the screen, clicks, types, and checks that it worked.
> L7: Dardo is an open-source agent for your computer that you talk to. It hears you
> L145: There is nothing to choose. Claude Code with Sonnet 5.6 thinks and talks with


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `088e04fbb325` · [字段定义](../../DATASET.md)*
