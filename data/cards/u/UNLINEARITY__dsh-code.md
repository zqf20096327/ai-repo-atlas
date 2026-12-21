# UNLINEARITY/dsh-code

⭐ 49 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/UNLINEARITY/dsh-code) · 个人维护 · 中文 README

**为开发者提供 DeepSeek Harness 的终端编码交互界面**

DSH-Code 是构建在官方 @deepseek-ai/dsh-base 之上的 out-of-tree 终端界面包，将 DeepSeek Harness 的 Agent、会话、工具、技能、权限、沙箱、上下文压缩与插件服务带入终端。覆盖会话管理（/resume、/fork、Markdown 导出、token 四桶统计）、每会话 Agent Preset、模型与 provider 管理、子代理（/spawn、/tell）、Git diff 查看、只读代码 /review、排队与转向消息机制，以及 Wave/Aurora/Pulse 模型切换动画。安装依赖 Node.js 特定版本与配套 dsh 版本，通过 npm 全局安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于官方 dsh-base 的终端编码界面，复用 Harness 的会话/工具/插件/沙箱服务
- 排队（queue）与转向（steer）两种消息发送机制及颜色区分
- /review 只读代码审查，产出 P0-P3 优先级与文件锚点的发现
- 子代理管理：/spawn 委派任务、/tell 续聊、/agents 查看

## 适用场景

- 在终端里用 DeepSeek Harness 完成写代码到审查变更的流程
- 按目录与时间检索并恢复历史编码会话
- 将任务委派给子代理并继续跟进对话

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: **DSH-Code is a terminal coding interface for DeepSeek Harness (`dsh`).** It is composed as an out-of-tree bundle o
> L56: DSH-Code brings DSH Agents, models, tools, and durable sessions directly into the terminal, covering the complete w

## 星数曲线

```mermaid
xychart-beta
    title "UNLINEARITY/dsh-code 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-17", "2026-12-21"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 50, 49, 49]
```

2026-11-22 49 → 2026-12-21 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a8912c70aead` · [字段定义](../../DATASET.md)*
