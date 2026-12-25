# karmaniverous/n8n-nodes-openclaw

⭐ 19 · TypeScript · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/karmaniverous/n8n-nodes-openclaw) · [官网](https://docs.karmanivero.us/n8n-nodes-openclaw/) · 个人维护

**在 n8n 工作流中调用 OpenClaw Gateway API 的社区节点包**

为 n8n 提供的社区节点包，通过 OpenClaw Gateway 的 POST /tools/invoke 端点调用 OpenClaw 实例：以 Resource 下拉形式暴露 20 个工具，覆盖会话管理、消息收发、cron 任务、浏览器控制、Shell 命令执行、图像分析、语音合成、网页抓取与搜索等。每个资源支持 Raw Mode 发送任意 JSON 参数。凭据通过 Gateway URL 与 Token 配置；Gateway 部分状态管理命令不在 HTTP API 内，需借助 n8n 内置 Execute Command 节点运行 CLI 实现。支持 n8n 界面安装或 npm 手动安装，附示例工作流文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 Resource 工具：会话、消息、cron、浏览器、命令执行、图像分析等
- 所有资源支持 Raw Mode，可发送任意 JSON 参数
- 提供 examples/ 目录下可直接导入的 n8n 工作流
- 支持子 agent 派生与跨会话消息传递

## 适用场景

- 在 n8n 工作流中自动化管理 OpenClaw 会话与消息
- 编排定时任务与网页搜索结果推送
- 在工作流中控制浏览器抓取网页内容

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: n8n community nodes for the OpenClaw Gateway API.
> L5: Control your OpenClaw instance from n8n workflows — manage sessions, send messages, run cron jobs, search the web, e
> L103: This node calls the OpenClaw Gateway's `POST /tools/invoke` endpoint. Each resource/action combination maps to a t

## 星数曲线

```mermaid
xychart-beta
    title "karmaniverous/n8n-nodes-openclaw 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `74ed1e8c1135` · [字段定义](../../DATASET.md)*
