# MisterCatYes/Project-KAT

⭐ 3 · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/MisterCatYes/Project-KAT) · 个人维护

**接入 Gemini 的 Discord 聊天机器人，带记忆与服务器工具**

用 Python 编写的开源 Discord 机器人，通过 Google Gemini API 生成聊天回复，可记住关于用户的信息，并内置供服务器所有者使用的管理工具。设置流程为：申请 Gemini API key、在 Discord 开发者平台创建机器人并获取 token、收集自己的用户 ID，填入修改脚本后运行 setup.py 启动；在服务器创建名为 KAT 的频道后可自动响应全部消息而无需 @ 提及。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Google Gemini API 的 Discord 聊天回复
- 记住关于频道成员的信息
- 内置面向服务器所有者的服务器管理工具
- 创建名为 KAT 的频道即可自动响应全部消息

## 适用场景

- 在 Discord 服务器里与 AI 机器人聊天
- 让机器人记住成员的相关信息
- 给服务器所有者提供内置管理工具

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A discord BOT that runs off an API you can chat to and Mess with
> L7: 1. First you must get a gemini API key ( DO NOT SHARE THIS ) https://aistudio.google.com/docs

## 星数曲线

```mermaid
xychart-beta
    title "MisterCatYes/Project-KAT 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d2cd267f6a17` · [字段定义](../../DATASET.md)*
