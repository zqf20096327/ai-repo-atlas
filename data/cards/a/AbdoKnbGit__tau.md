# AbdoKnbGit/tau

⭐ 439 · TypeScript · 推送 2026-12-19 · [GitHub](https://github.com/AbdoKnbGit/tau) · 个人维护

**面向开发者的自适应编码 Agent CLI，内置 30 家供应商适配**

Tau 是一个终端内运行的编码 Agent 工具（coding harness）：通过 npm 安装后用 `/login` 选择供应商即可使用，内置 30 个供应商的原生适配器（直连各家 API，非路由/代理层）。Agent 循环包含工具、skills、subagents、MCP、LSP 与 hooks；提供会话编排（orchestrate/peer）、终端内渲染（Mermaid/LaTeX/图片/表格）、影子 git 快照与 `/rewind` 回溯、免配置 web 搜索、远程/共享会话、持久 Python kernel 与浏览器自动化。语言服务器默认关闭以降低启动内存，可选开启。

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

- 30 个供应商原生适配器，直连 API，支持流式与限流处理
- 完整 agent 循环：工具、skills、subagents、MCP、LSP、hooks
- 影子 git 快照与 /rewind 支持代码/对话回滚
- 持久 Python kernel 将多文件工作流压缩为单轮执行

## 适用场景

- 在终端里让 Agent 规划、执行并自检编码任务
- 在多个供应商/模型间切换并编排并行会话
- 让 Agent 通过真实 Chrome 窗口完成网页操作与前端调试
- 用手机扫码远程查看并控制本机上的 Agent 会话

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Tau is an adaptive coding harness that is simple to use. It costs less to run, gives you higher quality output, and
> L53: 30 providers with native adapters. See the full list and per-provider notes in **PROVIDERS.md**.
> L63: Everything a full agent loop needs is built in: tools, skills, subagents, MCP servers, LSP and hooks. It all works 

## 星数曲线

```mermaid
xychart-beta
    title "AbdoKnbGit/tau 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 430 --> 440
    line [431, 432, 433, 434, 435, 436, 437, 438, 439, 439]
```

2026-11-22 431 → 2026-12-21 439（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c320abda9662` · [字段定义](../../DATASET.md)*
