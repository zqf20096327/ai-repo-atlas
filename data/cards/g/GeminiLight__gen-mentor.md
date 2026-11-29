# GeminiLight/gen-mentor

⭐ 137 · TypeScript · CC0-1.0 · 推送 2026-10-23 · [GitHub](https://github.com/GeminiLight/gen-mentor) · [官网](https://genmentor.aurax.live) · 组织维护

**面向学习者的 LLM 多智能体目标导向智能辅导系统**

WWW 2025 论文 GenMentor 的官方实现，以单一 Next.js 应用交付：用户给出目标后，九个协作 agent 依次完成目标细化、技能差距识别、学习者画像构建、学习路径排期、知识点讲解文档起草与整合、测验生成、学习者反馈模拟和对话式辅导。无账号与服务端数据库，学习者档案存于浏览器并可导入导出 JSON；agent 调用走 OpenAI 兼容端点或 Anthropic API，支持用户自带密钥及无密钥回放模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 agent 分工协作：目标细化、技能差距、排期、内容生成、测验、辅导对话
- 无账号无服务端数据库，学习者档案存浏览器并可导出/导入 JSON
- 支持 OpenAI 兼容端点与 Anthropic API，用户可自带密钥
- GENMENTOR_LLM_MODE=replay 提供录制数据回放，无需密钥即可运行

## 适用场景

- 为个人学习目标生成个性化学习路径、讲解文档和测验
- 部署为公开辅导应用，访客自带 API key 使用
- 复现论文中的多智能体 ITS 实验与提示词评估

## 场景标签

`多智能体` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  LLM-powered & Goal-oriented Tutoring System
> L10: GenMentor is the official implementation of *LLM-powered Multi-agent Framework for Goal-oriented
> L18: JSON file. Agent calls run inside the app's API routes against any OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "GeminiLight/gen-mentor 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-29"]
    y-axis "stars" 132 --> 138
    line [133, 134, 135, 133, 136, 137, 137]
```

2026-10-27 133 → 2026-11-29 137（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `76f46d5522ae` · [字段定义](../../DATASET.md)*
