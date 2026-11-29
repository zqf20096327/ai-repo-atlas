# YogurtJ/OhMyBuddy

⭐ 84 · JavaScript · ISC · 推送 2026-11-26 · [GitHub](https://github.com/YogurtJ/OhMyBuddy) · [官网](https://github.com/YogurtJ/OhMyBuddy#readme) · 个人维护 · 中文 README

**自托管个人 AI 助理：带可见长期记忆，浏览器/手机/微信可用**

基于 Pi coding agent 构建的自托管 Web 应用，分两部分共享同一运行时：Buddy 个人助理（长期记忆、笔记本、习得技能，记忆变更以回执展示且可编辑撤销）与 Workspace 编码代理工作区（线程、流式工具调用、diff、子代理、定时任务）。自带模型接入 Claude/GPT/Gemini/DeepSeek/Qwen 等多家 API key 或 OpenAI 兼容端点，可选装微信连接器收发消息与文件，密钥与历史留在本机。需 Node.js 22、bash 与 ripgrep，从 Releases 下载 tar.gz 安装，无需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Buddy 长期记忆与技能，变更以回执展示、可审查编辑撤销
- Workspace 提供线程、子代理、diff、定时任务与 !command 执行
- 多提供方接入：Anthropic/OpenAI/Gemini/DeepSeek/Qwen/Kimi 等，含 OpenAI 兼容端点
- 微信连接器可对话、收发文件与定时通知

## 适用场景

- 在自己电脑上运行一个跨设备记住我的私人 AI 助理
- 在桌面发起编码任务、手机或微信上继续查看与接管
- 通过对话生成图片/视频并用语音朗读回复

## 场景标签

`AI 助手` `编码 Agent` `图像生成` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L5: **A self-hosted AI buddy that remembers you and gets real work done, from any browser, your phone or WeChat.**
> L30: - **Buddy: a personal assistant that knows you.** A Buddy has a name, a look and a personality. It keeps one ongoin
> L38: - **Your models, your keys, your machine.** Use any provider Pi supports, including Anthropic, OpenAI, Google Gemin

## 星数曲线

```mermaid
xychart-beta
    title "YogurtJ/OhMyBuddy 星数(近 12 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-25", "2026-11-28", "2026-11-29"]
    y-axis "stars" 59 --> 86
    line [61, 62, 66, 68, 76, 81, 82, 81, 82, 83, 84, 84]
```

2026-10-30 61 → 2026-11-29 84（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-30 · 置信度 high · 依据 README sha `0d207ed0e836` · [字段定义](../../DATASET.md)*
