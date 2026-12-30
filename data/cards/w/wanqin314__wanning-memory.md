# wanqin314/wanning-memory

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/wanqin314/wanning-memory) · 个人维护 · 中文 README

**AstrBot 长期记忆插件：原文归档与检索，为角色提供记忆材料**

运行于 AstrBot（要求 >=4.24.2,<5）的记忆插件，将对话按 episode 追加归档、异步提炼为七类痕迹（fact/observation/speculation 等），同一事件以版本链追加不改写。检索采用关键词 FTS 与向量（默认 Ollama bge-m3）三路加权，支持时间/场景/人物筛选与向量失败降级。提供走神、群聊主动发话、自我思考、两段式预想等可选功能，均默认关闭或需显式开启。数据存于本地 SQLite 不上传，带 webui.py 本地面板与 5 个测试脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原文只追加的 episode 归档与记忆版本链
- 关键词 FTS + 向量混合检索，向量失败自动降级关键词
- 本地 SQLite 存储，不外传数据
- webui 面板可查看版本链、检索记录与预想日志

## 适用场景

- 为 AstrBot 聊天角色积累和检索长期对话记忆
- 需要记忆只追加不改写、保留改口历史的场景
- 本地部署且数据不出本机的聊天记忆方案

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: AstrBot 插件，作者：婉清。MIT License。
> L56: - 关键词 FTS + 向量（默认 Ollama `bge-m3`，可配置）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `41d00dabc0d5` · [字段定义](../../DATASET.md)*
