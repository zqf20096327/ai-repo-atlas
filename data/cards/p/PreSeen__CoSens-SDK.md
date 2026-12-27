# PreSeen/CoSens-SDK

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PreSeen/CoSens-SDK) · [官网](https://cosens.ai) · 组织维护 · 中文 README

**为 Agent 开发者提供任务记录与可复用 Recipe 生成的 SDK**

CoSens 提供 Python 与 TypeScript 双语言 SDK，将已确认的任务执行证据转化为可复用 Recipe。SDK 提供两种模式：Cloud 模式通过 RSI 网关上传指定证据文件（支持 CN/US 区域与 API key），Local 模式在本机运行 Worker 并使用本地 SQLite 队列。核心机制包括：OpenAI 客户端包装器为 Responses/Chat Completions 调用添加上下文检索与工具处理（600 ms 共享检索预算，P95 ≤400 ms 目标）、Memory 读写工具集、Task/Execution/Revision API、基于 Rubric 的 Recipe 测试与发布。文档注明学习与记忆删除指令不可强制执行，需应用自行设置硬边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Python 与 TypeScript 双 SDK，提供一致的 Execution/Rubrics/Recipe 原子函数
- OpenAI 客户端包装器：为 create 调用添加记忆检索、Recipe 目录与 CoSens 工具处理
- Cloud 网关与本地 Worker（SQLite 队列）两种运行模式
- Worker 比对候选与现有 Recipe、生成规则与归因分析后发布通过测试的版本

## 适用场景

- 让 Agent 从用户反馈修正中学习出可每周复用的任务流程
- 为 Agent 应用接入用户画像、记忆与 Recipe 检索
- 以无人值守模式批量评估学习执行的发布结果
- 本地运行 Worker 处理证据并按区域网关发布 Recipe

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: CoSens turns confirmed task evidence into reusable Recipes. The SDK is available in TypeScript and Python. Both prov
> L5: - **Cloud (default)**: `RSIClient()` sends the evidence files you name to the CoSens RSI gateway. Select `region` (`
> L9: Host Hook → SDK → (cloud service | local SQLite queue) → worker

## 星数曲线

```mermaid
xychart-beta
    title "PreSeen/CoSens-SDK 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-16", "2026-12-27"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-28 17 → 2026-12-27 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `94b882dd30bd` · [字段定义](../../DATASET.md)*
