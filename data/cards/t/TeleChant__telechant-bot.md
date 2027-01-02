# TeleChant/telechant-bot

⭐ 4 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/TeleChant/telechant-bot) · 个人维护 · 中文 README

**在 Telegram 话题群里运行本地 ComfyUI 出图流程的机器人**

TeleChant 将本地 ComfyUI 的图像生成工作流接入 Telegram：在开启 Topics 的群组中发送提示词即可生成图片，可远程修改 checkpoint、sampler、steps、CFG、分辨率与放大倍数，支持取消任务、生成变体、下载原始 PNG。首次运行提供引导式设置（选择语言、定位或安装 ComfyUI、通过 BotFather 创建机器人、扫码绑定所有者）。权限按群组分层：管理员可改生成设置与强制提示词，普通成员仅可生成；默认强制负面提示词为 NSFW。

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

- 通过 Telegram 话题远程控制本地 ComfyUI 生成参数与队列
- 强制正向/负面提示词分层管理（话题/群组/全局），默认 NSFW 负面提示
-  Spoiler 折叠、reroll/hires 参数保留、每群组独立设置
- 所有者注册与 Allowed users 两种访问限制机制

## 适用场景

- 在 Telegram 群里和成员一起用我自己的电脑生成图片
- 手机上远程调整 checkpoint、CFG 和分辨率参数
- 给群成员开放生图同时限制谁能使用机器人

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: TeleChant runs your local ComfyUI image workflow from Telegram. Send a prompt in a topic, follow the job's progress,
> L7: - Change the checkpoint, sampler, steps, CFG, resolution, and upscale factor from Telegram.

## 星数曲线

```mermaid
xychart-beta
    title "TeleChant/telechant-bot 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ee0b587ae3ce` · [字段定义](../../DATASET.md)*
