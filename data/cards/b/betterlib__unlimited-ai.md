# betterlib/unlimited-ai

⭐ 23 · TypeScript · ISC · 推送 2026-12-31 · [GitHub](https://github.com/betterlib/unlimited-ai) · [官网](https://www.npmjs.com/package/unlimited-ai) · 个人维护 · 中文 README

**Node.js 开发者调用 Voids API 聊天补全的封装库**

一个用 TypeScript 编写的 Node.js 库，封装 Voids API 的聊天补全接口。提供类实例与函数式两套 API，支持多轮对话（基于会话 ID 自动管理历史）、静态上下文（系统提示/少样本示例）、流式输出、会话导入导出（JSON 可序列化，可跨重启恢复）、模型列表获取与模糊搜索。依赖通过 npm 安装，v7 起用 ofetch 替代 axios；v6.x 及以下不再支持。README 明确本库与 Voids API 无隶属关系，API 问题不应在本仓库开 issue。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于会话 ID 的多轮对话历史管理，支持跨重启导出/导入
- 静态上下文（system 提示与初始消息）链式设置
- 流式输出（AsyncGenerator 逐块返回）与请求重试选项
- 模型列表获取与按关键词模糊搜索模型 ID

## 适用场景

- 在 Node.js 项目中调用 Voids API 进行文本生成对话
- 维护多个用户各自的对话历史（按会话 ID 隔离）
- 流式渲染模型回复到终端或 Web 界面

## 场景标签

 · 领域:LLM 基础设施/API 封装

## 证据(README 行号)

> L5: Fast, minimal Node.js wrapper for the Voids API AI chat completions.
> L17: Conversation history is now supported via conversation IDs — previously, every call was stateless.
> L495: console.log(config.API_URL);    // https://api.voids.top/v1/chat/completions

## 星数曲线

```mermaid
xychart-beta
    title "betterlib/unlimited-ai 星数(近 2 点)"
    x-axis ["2026-12-20", "2027-01-02"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-20 23 → 2027-01-02 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d17323894dd8` · [字段定义](../../DATASET.md)*
