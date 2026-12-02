# ParisNeo/lollms

⭐ 107 · Vue · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/ParisNeo/lollms) · [官网](https://lollms.com) · 个人维护

**多用户自托管 LLM 聊天服务：RAG、人格系统、多模态**

基于 FastAPI 后端与 Vue/Tailwind 前端的自托管聊天应用，通过 lollms-client 库接入多种 LLM 后端，支持流式输出、多模态图片输入、基于 safe_store 的 RAG（按用户划分 DataStore，可共享并配置权限）。提供多用户 token 认证、好友与私信系统、管理面板（用户管理与 LLM/TTI/TTS 绑定配置）、讨论导入导出，以及以文件系统文件夹（handbag）形式定义和分发的人格系统。通过 run.sh/run_windows.bat 脚本安装，配置经 .env 文件管理，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多用户 token 认证，数据按用户隔离
- RAG：多 DataStore、多种文件类型、按讨论开关并可共享
- 文件系统式人格（handbag：SOUL.md/tools/skills/rag），zip 上传与 zoo 安装
- Swagger/ReDoc API 文档与 Voices Studio 语音配置

## 适用场景

- 自托管一个支持多用户的 LLM 聊天服务
- 把个人文档组织成 DataStore 做检索增强问答
- 创建并在用户间共享自定义 AI 人格

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L9: A multi-user FastAPI backend and responsive Vue/Tailwind CSS frontend application designed to provide a chat interfa
> L19: * **LLM Integration:** Uses `lollms-client` to interact with various LLM backends.

## 星数曲线

```mermaid
xychart-beta
    title "ParisNeo/lollms 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-23", "2026-11-29", "2026-12-02"]
    y-axis "stars" 101 --> 108
    line [103, 104, 102, 106, 105, 106, 107, 107]
```

2026-10-30 103 → 2026-12-02 107（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4de2da727afd` · [字段定义](../../DATASET.md)*
