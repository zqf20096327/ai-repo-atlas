# damianvtran/local-operator

⭐ 235 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/damianvtran/local-operator) · [官网](https://local-operator.com) · 个人维护

**在自己机器上运行多 agent 组织的本地运行时**

Local Operator 是托管、监督并连接 agent 的本地运行时：单个会话可规划任务、调用工具、浏览与记录状态；组建团队后由 manager 向受限工具的 worker 分派工作，会话间通过 hub/send 互发消息并可定时唤醒续跑。提供桌面应用、Textual 终端 UI、npm 安装的图形端与手机 web relay。接入已有订阅账号（ChatGPT、Claude 等）或 API key，也支持 LM Studio/Ollama/vLLM/llama.cpp 本地服务；写入与执行前需用户批准。MIT 许可，移动原生应用仍在开发中、未上架商店。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- manager-worker 组织：角色即能力边界（reviewer 无编辑工具），限制跨层级继承
- 跨会话消息 hub/send，送达双方留回执，仅限本机回环
- 订阅账号轮换池 + 模型 fallback 链，/usage 显示额度与花费
- 桌面端含可被 agent 驱动的 Chromium 浏览器面板与文件画布

## 适用场景

- 在本机组建多 agent 团队并行处理编码、评审类任务
- 用已有 ChatGPT/Claude 订阅驱动本地 agent 而不另购 API
- 通过手机 web relay 远程查看并干预家中机器上的会话
- 多台机器组成 mesh，跨设备移动会话

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Local Operator** is the runtime that hosts, supervises and connects your
> L17: runs on your machine, asks before it writes or executes, draws on the ChatGPT,
> L235: |LM Studio, Ollama, vLLM, llama.cpp, OpenAI-compatible|`/login`, your own server, optional token (guide)|

## 星数曲线

```mermaid
xychart-beta
    title "damianvtran/local-operator 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 228 --> 237
    line [229, 231, 232, 234, 235, 234, 235, 236, 235, 235]
```

2026-11-24 229 → 2026-12-23 235（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `cd6846de4ddf` · [字段定义](../../DATASET.md)*
