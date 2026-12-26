# bsimone0/vabs

⭐ 16 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/bsimone0/vabs) · 个人维护

**终端里轮换免费模型的 AI 编码助手，支持手机与语音控制**

在本地计算机运行的终端编码与电脑管理助手，通过轮换 Gemini、Groq、OpenRouter 等免费模型工作，并在配额用尽时切换到下一个提供方，内置检查阻止任何付费调用。命令在 Linux 沙箱中隔离运行，密钥不发送给模型，每个变更可用 annulla 撤销。可选将 Claude Code 作为低用量"大脑"：自动路由任务到免费模型、委托读取、配额临界时切换。支持手机经 Tailscale 网页控制、离线语音命令、systemd 定时任务与 Obsidian 笔记。界面仅意大利语，仅在 Linux x86_64 实机测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免费模型轮换机制：配额用尽自动切换，检查阻止付费调用
- 可选 Claude Code 作为"大脑"，自动路由与配额切换（自称测试中用量约为直接使用的 1/8）
- Linux 沙箱隔离命令、Yes/No 确认与变更撤销
- 手机/其他 PC 经 Tailscale 网页控制，离线语音命令

## 适用场景

- 不想付费 API key、用免费额度在终端完成编码任务
- 已有 Claude Code 订阅，希望降低其配额消耗
- 从手机远程指挥家用电脑执行任务
- 配合 Ollama 在无网络环境使用本地模型

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: V.A.B.S is a coding and PC-management assistant that runs **on your computer** and uses **free AI models**
> L19: - **Terminal chat** (classic interface or windowed `--tui`) that works in the folder where you open it.
> L30: If you already have **Claude Code** with your own subscription, V.A.B.S uses it as the "brain" but makes it consume

## 星数曲线

```mermaid
xychart-beta
    title "bsimone0/vabs 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 17
    line [5, 8, 9, 11, 13, 15, 16, 16]
```

2026-12-14 5 → 2026-12-26 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `64aaf082a907` · [字段定义](../../DATASET.md)*
