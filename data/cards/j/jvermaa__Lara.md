# jvermaa/Lara

⭐ 4 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/jvermaa/Lara) · [官网](https://youtu.be/LNCDzzvKdH8) · 个人维护

**macOS 本地语音助手：听语音、读屏幕并代为操作**

面向 Apple Silicon Mac 用户的设备端语音助手：按住 Right Option 说话，语音识别、屏幕读取与任务执行全部本地完成，不使用云端、账户、API key 与遥测。流程为听、看、用本地模型思考、检查、执行、回复；模型用 llama.cpp 的 llama-server（Metal 构建）在 127.0.0.1 提供服务，语音识别用 Parakeet TDT，模型为 Qwen。带安全模式（支付/删除/发送前确认、不输入密码框）。需源码构建，v0.1.0 仅在单台 M1 Pro 上测试，且仅支持合成语音。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 100% 设备端运行：无云端、无账户、无 API key、无遥测
- 按住 Right Option 语音下达指令，读取屏幕后代为执行任务
- 支付、删除、邮件发送前强制确认，Esc 双击停止
- llama.cpp + Metal 本地推理，模型 Qwen（Apache-2.0）

## 适用场景

- 语音让 Mac 打开应用、建文件夹、操作网页视频
- 用本地模型查询日程等屏幕信息，保护隐私
- 给视障或免手操作场景提供语音控制电脑的方式

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  How Lara works: Listen, See, Think with a local model, Check, Act, Reply, all on your Mac
> L28: **100% on your Mac: no cloud, no account.** No API key and no telemetry.
> L7:  Speak to your Mac. Lara reads your screen and does the task for you.

## 星数曲线

```mermaid
xychart-beta
    title "jvermaa/Lara 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d8b4c5df1da3` · [字段定义](../../DATASET.md)*
