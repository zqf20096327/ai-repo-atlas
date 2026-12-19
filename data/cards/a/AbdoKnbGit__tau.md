# AbdoKnbGit/tau

⭐ 438 · TypeScript · 推送 2026-12-18 · [GitHub](https://github.com/AbdoKnbGit/tau) · 个人维护

**开发者的自适应编码 Agent CLI，自带多模型接入与完整工具链**

以 npm 安装的终端编码 Agent（harness）：内置完整 agent loop（工具、技能、子代理、MCP、LSP、hooks），为 30 个 provider 提供原生适配器直连各家 API，无代理层。支持编排多个本地会话并行工作、终端内渲染 Mermaid/LaTeX/表格/图片、影子 git 快照时间回滚、持久 Python 内核批量处理、Chrome 浏览器自动化、手机远程控制与共享会话。要求 Node.js 24 LTS（20.19+ 可运行）、Git、Bash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个 provider 原生适配器，直连各 provider API
- 内置完整 agent loop：工具、技能、子代理、MCP、LSP、hooks
- 影子 git 快照支持保存、diff 与恢复的时间回溯
- 持久 Python 内核把多文件工作流压缩为单轮执行

## 适用场景

- 在终端里用多个模型 provider 完成编码任务
- 编排多个并行 agent 会话处理不同文件夹的工作
- agent 改坏代码后从快照恢复到之前状态
- 用手机扫码远程查看和推进机器上运行的会话

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Tau is an adaptive coding harness that is simple to use. It costs less to run, gives you higher quality output, and
> L63: Everything a full agent loop needs is built in: tools, skills, subagents, MCP servers, LSP and hooks. It all works 

## 星数曲线

```mermaid
xychart-beta
    title "AbdoKnbGit/tau 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-19"]
    y-axis "stars" 430 --> 439
    line [431, 432, 433, 434, 435, 436, 437, 438, 438]
```

2026-11-20 431 → 2026-12-19 438（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e29c407d167` · [字段定义](../../DATASET.md)*
