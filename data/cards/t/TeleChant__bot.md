# TeleChant/bot

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/TeleChant/bot) · 个人维护 · 中文 README

**通过 Telegram 远程提交并运行本地 ComfyUI 生图任务**

TeleChant 是一个将本地 ComfyUI 工作流接入 Telegram 群组的机器人：用户在话题中发送提示词即可提交生图任务，跟踪进度并收到图片回复。支持从 Telegram 修改 checkpoint、采样器、步数、CFG、分辨率与放大倍数，取消任务、生成变体、下载原始 PNG；由 Bot owner 通过二维码注册并可远程安装组件（hires upscaling、image to tags）。依赖 uv 与 Python 3.10+，访问控制依赖 Telegram BotFather 的 Restrict bot usage 设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Telegram 群组话题提交任务并跟踪生图进度
- 可远程调整 checkpoint/sampler/steps/CFG/分辨率/放大倍数
- Bot owner 二维码注册，可从 Telegram 安装宿主组件
- 群组级与话题级提示词、语言、spoiler 设置分层管理

## 适用场景

- 让群成员通过 Telegram 一起使用家里或服务器上的 ComfyUI 显卡出图
- 在外出时用手机远程控制本地生图队列
- 在可信群组内共享生图并按话题管理参数

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: TeleChant runs your local ComfyUI image workflow from Telegram. Send a prompt in a topic, follow the job's progress,
> L7: - Change the checkpoint, sampler, steps, CFG, resolution, and upscale factor from Telegram.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `19c5f04f0a1f` · [字段定义](../../DATASET.md)*
