# taylorsatula/mira

⭐ 483 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/taylorsatula/mira) · [官网](https://www.miraos.org) · 个人维护

**自托管个人 AI 助手：单线程对话+自管理长期记忆实现持久性**

MIRA 起源于作者的食谱生成器项目，后演进为一个力求连续持久存在的数字实体应用：全生命周期仅一条对话线程，旧消息经睡眠式异步处理折叠为第一人称记忆，并按使用天数衰减或通过访问保活。记忆经语义相似度、实体图与重排序被动注入上下文；附带 Subcortical 检索准备层、Peanut Gallery 会话监督层，以及通过提示词迭代实现行为适配的 Text-Based LoRA 机制。含浏览器与终端客户端及自托管认证路径，另存在 miraos.org 托管版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 永久单线程对话与第一人称记忆折叠机制
- 按使用天数衰减的记忆自管理系统，无需人工清理
- Text-Based LoRA：基于对话反馈迭代更新系统提示词
- 工具从文件系统自动发现注册，支持临时启用与固定

## 适用场景

- 搭建一个能跨会话记住我偏好与历史的个人助手
- 让助手自动整理长期项目中的决策与待办
- 接入 Home Assistant、邮件、天气等日常工具的对话入口

## 场景标签

`Agent 记忆` `AI 助手` `聊天机器人` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: Mira accomplishes the end goal of continuity and recall through a blend of asynchronous conversation processing akin
> L22: Memories are discrete synthesized information that is passively loaded into the context window through semantic sim
> L91: I decided to release MIRA as open source technology because I believe that what I’ve built here has the potential t

## 星数曲线

```mermaid
xychart-beta
    title "taylorsatula/mira 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-23", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 480 --> 486
    line [481, 483, 484, 485, 483, 484, 483, 483]
```

2026-11-06 481 → 2026-12-06 483（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `727d5efa78d0` · [字段定义](../../DATASET.md)*
