# taylorsatula/mira

⭐ 483 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/taylorsatula/mira) · [官网](https://www.miraos.org) · 个人维护

**自托管个人 AI 助手：以记忆机制实现单一永久对话的持久实体**

从一个菜谱生成器想法扩展而来的持续型数字实体项目：全程只有一条永久对话线程，通过异步会话处理（类比 REM 睡眠的段收敛）与主动上下文窗口管理维持连续性。核心机制包括第一人称记忆生成（带绝对时间戳与跨段引用）、按使用天数衰减的记忆公式、可加密且不衰减的 domaindoc 文档、响应前检索的 Subcortical 层与响应后观察的 Peanut Gallery 层，以及基于对话反馈更新系统提示词的 Text-Based LoRA 循环。工具自注册，含邮件、家庭助理、图像生成等预置集合。仓库含浏览器与终端客户端及自托管认证路径，miraos.org 托管版另加管理服务。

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

- 单一永久对话线程，旧内容折叠为第一人称记忆
- 记忆按使用天数衰减，经访问/引用可保留
- Text-Based LoRA：每 7 个使用日将对话反馈综合进系统提示词
- 工具从文件系统自发现注册，支持临时启用与固定

## 适用场景

- 自托管一个具备长期记忆的个人 AI 助手
- 让 AI 跨会话记住项目进展与用户偏好
- 通过 tools/ 目录的模式文档扩展自定义工具

## 场景标签

`AI 助手` `聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: Mira accomplishes the end goal of continuity and recall through a blend of asynchronous conversation processing akin
> L91: I decided to release MIRA as open source technology because I believe that what I’ve built here has the potential t

## 星数曲线

```mermaid
xychart-beta
    title "taylorsatula/mira 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-23", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 480 --> 486
    line [482, 481, 483, 484, 485, 483, 484, 483, 483]
```

2026-11-02 482 → 2026-12-05 483（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `561dcf1a2a36` · [字段定义](../../DATASET.md)*
