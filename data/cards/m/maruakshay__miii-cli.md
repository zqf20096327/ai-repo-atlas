# maruakshay/miii-cli

⭐ 45 · TypeScript · MIT · 推送 2026-10-27 · [GitHub](https://github.com/maruakshay/miii-cli) · [官网](https://miii.in/) · 个人维护

**开发者终端 AI 编码 agent：规划、编辑、运行、测试代码**

以 npm CLI 分发的终端 AI 编码 agent，覆盖计划→编辑→运行→验证工作流：/plan 只读研究提案、fix 循环跑测试直至通过、done-check 用第二个小模型复核完成度、/rewind 回滚文件与对话。14+ 提供商可 /provider 会话中切换，本地模型时代码不出 localhost 且无遥测。每次文件写入与 shell 命令需确认，文件工具限工作目录。另提供 miii web 浏览器界面（仅监听 localhost）与 -p 无头模式供 CI/CD 脚本化。需 Node 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14+ LLM 提供商，/provider 可会话中途切换，本地支持 Ollama/LM Studio/llama.cpp/vLLM
- plan 模式只读提案，每次写入与 shell 命令先确认，/rewind 一并回滚文件与对话
- miii fix 循环运行测试修复直至通过，失败尝试自动回滚
- headless 模式 miii -p 支持 CI/CD 流水线与脚本调用

## 适用场景

- 离线或内网环境下用本地模型做代码重构与修 bug
- 在 CI/CD 流水线中用无头模式自动跑修复任务
- 接入自己的 Claude/GPT/Gemini API key 做结对编程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: miii — open-source AI coding agent for your terminal
> L5:  or run it 100% offline with Ollama, LM Studio, llama.cpp or vLLM.
> L28: npm i -g miii-agent

## 星数曲线

```mermaid
xychart-beta
    title "maruakshay/miii-cli 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-12-10"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 45, 45]
```

2026-11-11 42 → 2026-12-10 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `12547b9295b3` · [字段定义](../../DATASET.md)*
