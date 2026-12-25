# dadwritestech/parmanu

⭐ 16 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dadwritestech/parmanu) · [官网](https://parmanu.dev) · 个人维护

**面向小型本地开放权重模型的终端编码 Agent**

parmanu 是一个命令行编码 Agent，目标是让 9B 级小型本地模型进行规划、运行检查并请求帮助。它通过 OpenAI 兼容接口连接 llama.cpp、vLLM 等推理服务器，在项目目录中工作。提供会话分支/克隆/回退、权限模式（auto/default/acceptEdits/plan）、子代理与任务列表、MCP 服务器接入、技能与提示模板、从会话记录学习技能（anu learn）、headless/RPC/SDK 调用方式。npm 全局安装或安装脚本获取预构建二进制，无需编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对接任何 OpenAI 兼容服务器（llama.cpp、vLLM 等）
- 会话分支、/rewind 回退与记忆文件（AGENTS.md）
- 权限模式与 Claude Code 语法兼容的允许/询问/拒绝规则
- anu learn 从过去会话台账提取可审核的技能提案

## 适用场景

- 在本地硬件上用小型模型修复失败的测试
- 在终端中向模型提问并让它执行代码修改
- 通过 headless JSON 输出把 Agent 集成到自动化流程
- 配置 MCP 服务器为模型扩展工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: A coding agent for small local models. parmanu makes a 9B model plan, run your checks, and ask for help instead of 
> L15: It talks to any OpenAI-compatible server (llama.cpp, LlamaForge, vLLM) and works in your project directory.
> L40: npm i -g parmanu

## 星数曲线

```mermaid
xychart-beta
    title "dadwritestech/parmanu 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-25"]
    y-axis "stars" 4 --> 17
    line [5, 9, 8, 9, 10, 14, 15, 16, 16]
```

2026-12-06 5 → 2026-12-25 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6c34b75106ab` · [字段定义](../../DATASET.md)*
