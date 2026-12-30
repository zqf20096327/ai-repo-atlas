# Spaceswalker/SmallWhale

⭐ 122 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Spaceswalker/SmallWhale) · 个人维护 · 中文 README

**QQ 个人 AI 陪伴角色工程：带长期记忆与主动消息**

基于 AstrBot 与 NapCat（OneBot v11）搭建的个人 QQ 陪伴机器人工程，核心是记忆插件 astrbot_plugin_memories：后台写日记、压缩旧记录、按日期与对话上下文检索（BM25F + 同义词扩展，可选 bge-small-zh-v1.5 本地语义检索），并支持主动发消息、提醒与中文时间表达解析。仓库不包含作者本人的人设配置，需自行编写；当前版本 v0.2.1 前路径与设置可能变动，面向 Windows 部署流程编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆插件独立可用，结合日期与对话状态做召回
- 可选 bge-small-zh-v1.5 ONNX 量化本地语义检索，缺省走关键词检索
- 主动发消息与提醒机制，含中文日期解析与发送时段控制
- 附带转发消息解析、Windows OCR 截图识别等可选插件

## 适用场景

- 在 QQ 上搭建可记住日常对话的个人陪伴角色
- 让机器人早上能回答昨晚聊过什么这类时间性问题
- 通过对话设置提醒并接收主动私信
- 给机器人发错误截图让它读取并讨论报错内容

## 场景标签

`聊天机器人` `Agent 记忆` `OCR` · 领域:Agent 开发

## 证据(README 行号)

> L5: XiaoJing is a QQ bot I use for everyday conversations. She runs on AstrBot, keeps a diary, and sometimes messages me
> L28: The five plugins live in `astrbot/plugins/`. You can run the memory plugin on its own. The Live2D workbench runs se

## 星数曲线

```mermaid
xychart-beta
    title "Spaceswalker/SmallWhale 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 87 --> 125
    line [90, 122, 114, 112, 113, 114, 116, 119, 120, 121, 122, 122]
```

2026-12-01 90 → 2026-12-30 122（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3d4f243fed30` · [字段定义](../../DATASET.md)*
