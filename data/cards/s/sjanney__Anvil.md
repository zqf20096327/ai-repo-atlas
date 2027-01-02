# sjanney/Anvil

⭐ 13 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sjanney/Anvil) · 个人维护

**用编码代理在本地训练开源模型的桌面工作台**

Anvil 是一个用于训练开源模型的桌面应用（macOS/Linux，Electron 构建），用户选择模型与数据后启动训练，代理（Claude Code、Codex 等）可在设定限制内启动运行、读取指标并迭代。核心机制包括：按种子分组并判定结果是否超出随机波动、运行前征求批准、记录代码与数据指纹以复现。支持自定义训练脚本、LoRA 微调、SSH 与租用 GPU，数据与检查点保留在本地磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置结果显著性校验：按种子分组，区分真实提升与运气
- 代理循环审计 CLI（anvil audit），并为 Claude Code/Codex 提供插件
- 支持 MLX（Apple 芯片）与 PEFT（NVIDIA GPU/CPU）两条训练后端
- 内置 20+ 编码代理接入，支持代理团队分工与 MCP 调用

## 适用场景

- 在 Mac 或自有 NVIDIA GPU 上微调开源小模型
- 让编码代理自动启动训练并迭代超参，同时校验结果真实性
- 对比微调前后模型在同一批样例上的表现
- 通过 SSH 或 Runpod/Baseten 汇总管理多台训练机器

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L12: Anvil is a desktop app for training open models, with a coding agent doing as much of the work as you like. You pic
> L60: Pick an open model and a dataset and hit start. You can watch the loss curve as it trains. Anvil holds back some of
> L154: It's a desktop app for training, fine-tuning and testing open models with your coding agent. Training happens on y

## 星数曲线

```mermaid
xychart-beta
    title "sjanney/Anvil 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-31 6 → 2027-01-02 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `369e99db4843` · [字段定义](../../DATASET.md)*
