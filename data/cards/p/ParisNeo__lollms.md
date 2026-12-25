# ParisNeo/lollms

⭐ 110 · Vue · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ParisNeo/lollms) · [官网](https://lollms.com) · 个人维护

**面向多用户的自托管 LLM 聊天服务，含 RAG 与人格系统**

基于 FastAPI 后端与 Vue/Tailwind 前端的自托管聊天应用，通过 lollms_client 库接入多种 LLM 后端，提供流式回复、多模态（图片上传）聊天、基于 safe_store 的检索增强生成、多用户隔离与 token 认证、好友系统与私信、管理面板及 LLM/TTI/TTS 绑定配置。人格系统以文件系统 handbag 文件夹（SOUL.md、tools、skills、rag 等）定义并在运行时加载，支持全局/个人/共享三种作用域。安装依赖 Python 3.10+ 与 Git，通过 run.sh 或 run_windows.bat 脚本完成环境创建与启动。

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

- 多用户隔离数据、token 认证与管理面板
- 基于 safe_store 的 RAG，支持多 DataStore 与权限共享
- 人格系统以文件系统 handbag 文件夹定义，zip 上传或 zoo 安装
- 提供 Swagger UI 与 ReDoc API 文档

## 适用场景

- 自托管一个多用户 LLM 聊天服务
- 把个人文档组织成 DataStore 做检索问答
- 为不同用途创建并分享带工具与知识的人格配置

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: A multi-user FastAPI backend and responsive Vue/Tailwind CSS frontend application designed to provide a chat interfa
> L19: * **LLM Integration:** Uses `lollms-client` to interact with various LLM backends.
> L23: * **Retrieval-Augmented Generation (RAG):**

## 星数曲线

```mermaid
xychart-beta
    title "ParisNeo/lollms 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-06", "2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 105 --> 111
    line [106, 107, 108, 109, 110, 110]
```

2026-11-26 106 → 2026-12-25 110（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c57b5e99c5bd` · [字段定义](../../DATASET.md)*
