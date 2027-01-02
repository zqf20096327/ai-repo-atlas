# AntinomyLabs/Emptiness

⭐ 3 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/AntinomyLabs/Emptiness) · 组织维护

**终端里的极简编码 Agent：仅一个 bash 工具，模型自管上下文**

用 Rust 编写的终端 TUI 编码 Agent，源于微软 FreeHand 论文思路：只给模型一个 bash 工具，命令在沙箱内运行（macOS 原生、Linux 需 bubblewrap），可写入范围外操作需确认。模型可自行编辑和压缩上下文（/compact、/context edit），支持会话恢复、撤销/重做、成本预算与时间限制。登录方式覆盖 Anthropic/DeepSeek/OpenAI API key、ChatGPT OAuth 及 Vercel 网关，也可接任意 Claude Messages 格式服务端。项目自述处于实验性活跃开发阶段。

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

- 单 bash 工具设计，模型自行管理上下文
- 沙箱分级：read-only / workspace / yolo，网络与写入需授权
- 支持 ChatGPT OAuth、多家 API key 与自建 Claude 格式服务端
- /undo /redo 可回退对话与文件改动且保持 prompt cache

## 适用场景

- 在终端里让 AI 修复失败的测试或审查 diff
- 控制 token 消耗地跑轻量编码任务
- 接入本地或网关部署的开源模型做编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Emptiness is a small coding agent that runs in your terminal.
> L7: The model gets one tool, `bash`, and a context it can edit itself. Commands run in a sandbox: the agent works freely
> L9: Written in Rust. Works with Claude, OpenAI and DeepSeek models.

## 星数曲线

```mermaid
xychart-beta
    title "AntinomyLabs/Emptiness 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `19676ffa27ec` · [字段定义](../../DATASET.md)*
