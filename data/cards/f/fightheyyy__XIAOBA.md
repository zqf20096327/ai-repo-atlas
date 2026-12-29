# fightheyyy/XIAOBA

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-11-02 · [GitHub](https://github.com/fightheyyy/XIAOBA) · 个人维护 · 中文 README

**本地优先的个人 AI Agent，多角色执行代码/网页/桌面/飞书任务**

XiaoBa 是一个本地优先的开源个人 Agent 运行时：通过 CLI、飞书、微信或桌面入口对话，由 Main 负责沟通交付、专业角色（EngineerCat/BrowserCat/GuiCat/SecretaryCat 等 8 个角色）分工执行代码修复、浏览器操作、macOS GUI 操作与飞书工作流。可选启用 Jev V2 进行消息路由与动作选择，所有调用、工具结果与文件进入本地 Trace，支持 Case 重放、Test + Eval 验收与角色演进。需 Node.js ≥ 22.12，从源码运行，桌面预览包见 Releases。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Main 对话与 Jev 路由分离的执行架构，Runtime 校验后执行
- 8 个专业角色分工：代码、浏览器、macOS GUI、飞书工作流、评测与记忆维护
- 模型可选 OpenAI-compatible、Anthropic 或本地 Ollama
- Trace/Case 重放与 Test + Eval 验收机制，含 180 次场景运行的对照实验数据

## 适用场景

- 用对话让 Agent 修复构建失败并运行验证
- 后台查资料的同时继续聊天、追加约束、查询进度
- 通过飞书或微信入口委派任务并接收结果与提醒
- 把真实执行问题转成 Case 做评测与迭代

## 场景标签

`多智能体` `GUI 自动化` `模型评测` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: 一个本地优先的开源个人 Agent。和它持续对话，让专业角色接手代码、网页、桌面和飞书工作，把结果、文件与提醒带回原对话。
> L21: 从 **CLI、飞书、微信或桌面**进入，各入口复用同一套会话管理、工具执行和交付机制。模型可选 OpenAI-compatible、Anthropic 或本地 Ollama；角色依赖与 Skill 按需安装。
> L107: 前四个角色接手实际工作，后四个支持评测与改进，按需参与。Base 默认没有预装 Skill；可以显式安装独立 Skill。权限和使用方法见 Roles 与 Skills。

## 星数曲线

```mermaid
xychart-beta
    title "fightheyyy/XIAOBA 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b2ad18fcbb52` · [字段定义](../../DATASET.md)*
