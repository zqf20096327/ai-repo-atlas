# getsigit/sigit

⭐ 68 · Rust · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/getsigit/sigit) · [官网](https://zed.dev/acp/agent/sigit) · 组织维护

**在本地设备运行推理的模块化编程 Agent**

siGit Code 是一个运行于用户机器上的编程 Agent，默认通过 Onde Inference 端侧推理 SDK 在本地执行模型推理，也可选择使用 siGit Code Cloud。无需 API key 即可启动，兼容任何支持 Agent Client Protocol 的编辑器。提供编辑器接入（sigit --acp）、终端全屏聊天界面（sigit）与脚本/CI 无头模式（sigit run，输出 JSONL 事件与退出码）三种使用方式。核心为 Apache-2.0 开源，Cloud 与 Factory 为托管付费侧。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认端侧推理，无需 API key 即可启动
- 兼容任何支持 Agent Client Protocol 的编辑器（Zed/Xcode/VS Code/JetBrains 有设置指南）
- 支持终端聊天 UI、编辑器 ACP 接入、脚本/CI 无头 JSONL 模式
- 通过 cargo/brew/npm 等多渠道分发，含桌面与移动应用

## 适用场景

- 在本地设备上运行编程 Agent 而不依赖云端 API key
- 在 Zed、VS Code 或 JetBrains 等 ACP 编辑器中接入 Agent
- 在 CI 脚本中以无头模式执行提示并读取 JSONL 结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  A modular on-device inference coding agent. Core component of siGit Factory.
> L23: siGit Code runs on your machine and works in any codebase. Inference runs on-device by default through the Onde Inf

## 星数曲线

```mermaid
xychart-beta
    title "getsigit/sigit 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 61 --> 69
    line [62, 63, 64, 65, 64, 67, 68, 68]
```

2026-11-18 62 → 2026-12-17 68（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `412a435c8e98` · [字段定义](../../DATASET.md)*
