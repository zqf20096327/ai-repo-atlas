# bx2/GoHand

⭐ 3 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bx2/GoHand) · 个人维护

**终端里的独立 AI 编码 agent：Go 编写，支持并行工具执行与会话**

GoHand 是一个运行于终端的独立编码 agent，源自 Microsoft FreeHand 的移植后独立演进。用户通过 ChatGPT 订阅、OpenAI API key 或 OpenRouter 接入模型，在终端会话中让模型执行编码任务。支持并行工具执行、持久会话与文件检查点；提供安装脚本、/update 自更新、/changelog 与 doctor 环境检查等命令。需注意其以用户权限直接执行命令，无沙箱与审批提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行工具执行、持久会话与文件检查点
- 支持 ChatGPT 订阅、OpenAI API 与 OpenRouter 三种接入方式
- 提供安装脚本、SHA-256 校验与应用内自更新
- 带 doctor 环境检查与本地测试套件

## 适用场景

- 在终端中让 AI agent 直接执行编码任务
- 跨多次会话保持编码上下文并在出错时回滚文件
- 通过 OpenRouter 接入多家模型服务

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3: GoHand is an independent Go project that originated as a port of Microsoft's FreeHand (https://github.com/microsoft/
> L5: It is a standalone coding agent for the terminal. It connects to GPT with a ChatGPT subscription or OpenAI API key, 

## 星数曲线

```mermaid
xychart-beta
    title "bx2/GoHand 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `482500390c68` · [字段定义](../../DATASET.md)*
