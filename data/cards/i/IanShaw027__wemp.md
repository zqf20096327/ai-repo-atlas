# IanShaw027/wemp

⭐ 10 · TypeScript · 推送 2026-03-11 · [GitHub](https://github.com/IanShaw027/wemp) · 个人维护 · 中文 README

**OpenClaw 的微信公众号 AI 客服插件**

为 OpenClaw 提供微信公众号 channel 的 TypeScript 插件：支持客服消息收发与双 Agent 路由（已配对/未配对分别路由到 main 与 wemp-kf），提供 wemp-kf 初始化模板与知识库目录，知识库支持 local/dify/milvus 三种 provider，文本客服消息 outbound API 已闭环。README 标明 AES 加解密联调、OpenClaw runtime 真实适配验证等仍在进行中，属于开发中的项目。安装与配置说明位于 docs/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 Agent 路由模型（main / wemp-kf）
- 知识库 provider 结构支持 local/dify/milvus
- onboarding/scaffold 生成 IDENTITY/SOUL 等初始化文件
- 带 typecheck 与 node test 自动化测试

## 适用场景

- 给微信公众号接入 AI 客服机器人
- 按用户是否配对分流到不同 agent
- 基于 local/dify/milvus 知识库回答公众号咨询

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: 微信公众号 channel 插件设计与实现目录。
> L23: - 双 agent 路由模型
> L28: - 知识库 provider 结构（local / dify / milvus）

## 星数曲线

```mermaid
xychart-beta
    title "IanShaw027/wemp 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4eec15bb87c5` · [字段定义](../../DATASET.md)*
