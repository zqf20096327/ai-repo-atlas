# antonellof/saetta

⭐ 30 · C · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/antonellof/saetta) · [官网](https://saetta.dev) · 个人维护

**在 Apple Silicon Mac 上本地运行模型与编码代理的一体化工具**

Saetta 把一个以 C 与手写 Metal 内核实现的推理引擎和编码代理放进同一进程：Saetta Code 是 pi 代理的 C 移植，以单个二进制运行，无需 Python、Node 或独立服务器，支持工具调用与长共享前缀提示；同时提供 OpenAI 与 Anthropic 兼容的 API 服务器，以及将代理会话、终端、模型监控整合在一个窗口的 Mac 应用 Saetta.app。按 Mac 内存自动选择模型包，支持 LoRA 适配器与批量解码。需要 Apple Silicon M1 及以上、32 GB 及以上内存、macOS 26 或更高。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程运行代理与模型，提供 3 MB 级单个二进制，无需 Python/Node/服务器
- OpenAI 与 Anthropic 兼容的 API 服务器，可对接 Claude Code 与 pi
- 按 Mac 内存自动挑选模型包，/model 命令下载并切换
- Saetta.app 原生窗口整合代理会话、终端、Git 面板与监控页

## 适用场景

- 在 Mac 上本地运行编码代理修改项目代码
- 为 Claude Code、pi 等代理提供本地 API 服务
- 在同一窗口并排管理多个代理会话与终端
- 在 32 GB 内存 Mac 上按可用内存选择适配的模型包

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L4:  A coding agent for Apple Silicon Macs with the model inside it: a C port of pi that runs Qwen4-35B-A3B (up to 1M to
> L17: Saetta Code is a C port of the pi coding agent with the model running in the same process: one 3 MB binary, no Pyth
> L23: cd ~/src/my-project && saetta start code          # downloads the model that fits this Mac, then opens the agent

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/saetta 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11 --> 31
    line [12, 17, 20, 21, 23, 24, 25, 26, 28, 29, 30, 30]
```

2026-11-25 12 → 2026-12-19 30（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f35eff959595` · [字段定义](../../DATASET.md)*
