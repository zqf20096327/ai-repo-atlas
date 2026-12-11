# SaltyPretz3l/jenny

⭐ 47 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/SaltyPretz3l/jenny) · 个人维护

**本地优先桌面 AI 编码助手：本地模型对话与代码工具**

Electron 桌面应用，面向想在本地运行 AI 编码助手的用户。提供聊天、文件编辑、命令执行、图表生成，以及每步操作展示和执行前审批的机制；内置带终端的 Workspace IDE、项目看板、日历提醒和最多 8 人协作的 Team 模式。支持 Ollama、vLLM、llama-server 或任意 OpenAI 兼容端点，针对约 9B–35B 参数的中小模型设计；对话保存在本地。Windows 为受支持平台，Linux/macOS 为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每步操作展示与执行前审批卡片、变更 diff 展示
- 支持 Ollama/管理型 llama-server/vLLM/OpenAI 兼容端点，本地推理无需云账号
- 内置 Workspace IDE（Monaco、终端、文件管理）与项目看板
- Team 模式：一台主机托管最多 8 人协作，可共享项目与 GPU

## 适用场景

- 在本地模型上写代码、编辑文件并逐步审批 AI 的每一步操作
- 私有网络中连接已有 vLLM/OpenAI 兼容服务器使用
- 小团队通过 Team 模式共享项目与 GPU 协作开发
- 通过 Docker 在浏览器中托管一个沙箱化聊天环境

## 场景标签

`AI 助手` `编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3: **Jenny is an AI coding harness that keeps you in the loop.** It is built for local models and works with cloud ones
> L7: With a local model, Jenny processes your prompts locally; no cloud account is needed. You can use Ollama, managed ll

## 星数曲线

```mermaid
xychart-beta
    title "SaltyPretz3l/jenny 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-12 47 → 2026-12-11 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `57b302967fb0` · [字段定义](../../DATASET.md)*
