# getsigit/sigit

⭐ 64 · Rust · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/getsigit/sigit) · [官网](https://zed.dev/acp/agent/sigit) · 组织维护

**在本地设备上运行推理的模块化编码 Agent**

siGit Code 是一个在本机运行的编码 Agent，默认通过 Onde Inference 设备端推理 SDK 在本地执行模型推理，也可选用云端托管服务；启动无需 API key。提供三种使用方式：编辑器内通过 Agent Client Protocol 接入（sigit --acp）、终端全屏对话 UI、以及脚本/CI 中的 headless 模式（JSONL 事件与退出码）。分发覆盖 crates.io、npm、PyPI、Homebrew、NuGet、winget、Scoop、deb/rpm 等渠道，另有桌面与移动应用（当前其推理走云服务）。核心为 Apache-2.0，云服务为付费托管产品。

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

- 默认在设备端运行推理，无需 API key 即可启动
- 支持任何实现 Agent Client Protocol 的编辑器（Zed、VS Code、JetBrains 等）
- headless 模式输出 JSONL 事件与退出码，可用于脚本与 CI
- 命令行、桌面与移动应用多渠道分发

## 适用场景

- 在编辑器内通过 ACP 接入本地推理的编码 Agent
- 在终端用对话方式完成代码修改任务
- 在 CI 流水线中以 headless 模式运行 Agent 任务

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L23: siGit Code runs on your machine and works in any codebase. Inference runs on-device by default through the Onde Inf
> L64: - **In your editor.** Any ACP client starts `sigit --acp`. See ACP support.

## 星数曲线

```mermaid
xychart-beta
    title "getsigit/sigit 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05"]
    y-axis "stars" 55 --> 66
    line [58, 56, 58, 61, 62, 63, 64, 65, 64, 64]
```

2026-11-02 58 → 2026-12-05 64（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `102a6d4f207c` · [字段定义](../../DATASET.md)*
