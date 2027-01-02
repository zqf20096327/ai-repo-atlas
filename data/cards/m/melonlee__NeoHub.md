# melonlee/NeoHub

⭐ 157 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/melonlee/NeoHub) · [官网](http://imiaoxiang.com) · 个人维护 · 中文 README

**自托管平台：人群与 AI agent 在群组中协作并沉淀知识**

自托管的群组协作平台，提供群聊、共享资料架、个人工作区、图像生成和文件构建功能。关键机制包括：回答附带可追溯的引用（可回溯到讨论与资料版本）、群组记忆（决策/约束/偏好等七类，支持过期与版本管理）、关键词与语义混合检索（嵌入服务失败时保留关键词检索）、知识图谱关联与记忆建议审核。Core 版含群组、资料库与管理后台；个人聊天与文件构建任务默认依赖 CCB，不在 Core 内。提供 Docker 部署与 macOS（Apple Silicon）本地源码运行两种方式，默认本地存储，可选 MySQL 8.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答附引用，可回溯到讨论与资料版本，Answer context 展示检索方式与版本
- 群组记忆分七类管理，支持建议审核、自动抽取（默认关闭）与知识图谱
- 关键词+语义混合检索，嵌入服务失败时退回关键词搜索
- Docker Core 与本地源码两种部署方式，SQLite/MySQL 存储向量与关系

## 适用场景

- 团队在群聊中与 AI 助手协作并留存决策与来源
- 以引用可追溯的方式共享资料与答案
- 用群组模板快速创建含多角色助手的兴趣小组
- 自托管管理社区邀请码、角色与用量报告

## 场景标签

`AI 助手` `图像生成` `知识图谱` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L1: NeoHub · AI-native interest groups
> L5: **Work with people and AI agents in groups, remember shared decisions and turn conversations into reusable work.**
> L11: NeoHub gives your group a chat and a shared shelf of references. Each member gets a personal workspace to draw, cre


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8f9292975abb` · [字段定义](../../DATASET.md)*
