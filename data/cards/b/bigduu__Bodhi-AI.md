# bigduu/Bodhi-AI

⭐ 21 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bigduu/Bodhi-AI) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**与本地 AI agent 协作的桌面应用：读改文件、审查命令**

基于 Tauri 的开源桌面应用，用于在项目文件夹中与 AI agent 协作：用户选择模型，让 agent 读取或修改文件，并在对话中审查其执行的命令与审批请求。首次启动会下载并启动 Bamboo 引擎，加载 Bamboo 托管的 Lotus Next 界面，二者可在应用内管理与更新。支持从 README 中解析测试命令。会话存储在本机；配置的模型提供方与远程工具可能收到文件内容与命令输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选择模型后让 agent 读取/修改项目文件，并审查其运行的命令
- 从项目 README 中解析出测试命令（无需实际运行）
- 管理 Bamboo 引擎的启动/复用与健康状态，以及 Lotus Next 界面的更新
- 安装包覆盖 macOS（Apple Silicon）、Windows（x64/ARM64）与 Linux（x64/ARM64）

## 适用场景

- 让 AI agent 在指定项目文件夹中读取或修改文件
- 在对话中审查并批准 agent 执行的命令
- 在桌面端管理本地 agent 引擎与其 UI 组件的版本与更新

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: Bodhi is an open-source desktop app for working with an AI agent in a project folder. Choose your model, ask the age
> L15: On first launch, Bodhi downloads and starts the Bamboo engine and loads the Lotus Next interface. You can manage bo

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bodhi-AI 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-31"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 21, 21]
```

2026-12-01 20 → 2026-12-31 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3e2583b9929c` · [字段定义](../../DATASET.md)*
