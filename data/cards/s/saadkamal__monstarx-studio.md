# saadkamal/monstarx-studio

⭐ 24 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/saadkamal/monstarx-studio) · [官网](https://monstarx.com) · 个人维护

**在 Mac/Windows 从文件夹加载本地模型聊天并提供本地 OpenAI 兼容 API**

面向制作或修改模型的人（微调、adapter、新架构模型）的本地模型运行与聊天应用：从文件夹加载基础模型并可选挂载 adapter，提供聊天窗口与本地 OpenAI 兼容 API，避免命令行参数运行 adapter。Apple silicon 上提供 Memory Saver（5/10/15 GB 档位），将 MoE 专家权重留在 SSD 按需读取并配 draft model；内置文件读写型 Agent（Ask first/Work alone 权限、macOS 沙箱、撤销）、MCP 连接器、OpenRouter 托管模型对比。仅限实验与研究用途，应用商店版本无 Agent 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从文件夹加载 MLX/GGUF 模型与可选 adapter，提供本地 OpenAI 兼容 API
- Memory Saver：MoE 模型 5/10/15 GB 内存档位运行，专家权重按需从 SSD 读取
- 本地 Agent：读写文件、运行命令、MCP 连接器，带权限控制与撤销
- OpenRouter 托管模型接入与本地/托管双模型对比

## 适用场景

- 不需要终端命令行就能跑带 adapter 的微调模型
- 在 24 GB 内存 Mac 上用 5-10 GB 档位跑大参数 MoE 模型
- 让本地模型整理文件夹里的收据、重命名扫描件、修测试
- 把本地模型与 OpenRouter 托管模型并排对比回答质量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run a local model on your Mac or Windows PC, with an optional adapter, behind a clean chat window and a local OpenAI
> L7: MonstarX Studio is for people who make or modify models: fine-tunes, adapters, mixed-precision builds and architectu
> L67: In the GitHub desktop app for Mac and Windows, a model can work as an agent. Click **Agent** under the message box,

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/monstarx-studio 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 26
    line [4, 6, 15, 17, 18, 20, 21, 22, 23, 24, 24]
```

2026-12-16 4 → 2027-01-02 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `480ad479f6fe` · [字段定义](../../DATASET.md)*
