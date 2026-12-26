# olivertazuecobaraza-olipite/vera

⭐ 3 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/olivertazuecobaraza-olipite/vera) · 个人维护

**用自然语言描述任务，本地 LLM 生成终端命令的 CLI**

基于 Go 编写的单二进制 CLI：用户用自然语言描述想要执行的操作，由本机 Ollama 运行的本地模型生成对应命令及一行解释，用户确认后才执行，也可复制到剪贴板。自动检测操作系统、发行版、shell 与包管理器以匹配命令；自行检测并红色标记危险命令。`vera ollama` 可一键安装 Ollama 并下载模型，支持模型选择、删除与恢复下载。支持 macOS/Linux/Windows 的 x86-64 与 ARM64，无外部依赖。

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

- 本地 Ollama 推理，无需 API key，数据不出本机
- 检测 OS/distro/shell/包管理器并生成适配命令
- 危险命令自检并以红色标记原因
- 提供 Homebrew/winget/npm/deb/rpm/apk/Go 等多渠道安装，含构建证明与校验和

## 适用场景

- 不记得某操作对应命令时用自然语言直接生成
- 跨多种发行版和 shell 环境获得匹配的命令
- 执行前查看解释并复核危险命令

## 场景标签

 · 领域:开发者工具/命令行

## 证据(README 行号)

> L1: vera: ask for a terminal command in plain words and a local AI writes it for you
> L4: A local AI model running on Ollama: nothing leaves your machine.

## 星数曲线

```mermaid
xychart-beta
    title "olivertazuecobaraza-olipite/vera 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4e06707bf6e4` · [字段定义](../../DATASET.md)*
