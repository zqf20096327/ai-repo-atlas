# bigduu/Bodhi-AI

⭐ 20 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bigduu/Bodhi-AI) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**本地优先的开源桌面 AI 代理：读文件、跑命令、改项目**

基于 Tauri 的桌面端开源代理应用：选择一个项目文件夹和模型后，可让代理读取文件、执行命令或修改代码，工具调用与审批在聊天界面中呈现。桌面壳负责 Bamboo 运行时的启动、复用与健康检查，打包版会打开 Bamboo 托管的 Lotus Next UI。提供 macOS（Apple Silicon，13.5+）、Windows x64/ARM64 与 Linux x64/ARM64 安装包，也支持终端脚本与 Homebrew tap 安装，支持从源码构建。会话保存在本地。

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

- 本地优先：会话数据保存在用户电脑上
- 工具调用与审批在聊天界面中可视化
- 支持配置自定义 provider、key 与默认模型
- 管理 Bamboo 运行时的启动/复用与健康状态

## 适用场景

- 让代理读取项目 README 并找出测试命令
- 在本地对项目文件执行修改并逐条审批工具调用
- macOS/Windows/Linux 桌面上运行本地模型的代理任务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: Bodhi is an open-source desktop agent for your projects. Pick a folder and a model, then ask it to read files, run c
> L9: Recorded in Bodhi 2026.11.39 on macOS with a local model and a sample project.
> L13: The release has installers for Apple Silicon Macs (macOS 13.5+), Windows x64 and ARM64, and Linux x64 and ARM64.

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bodhi-AI 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e441c4ccedfa` · [字段定义](../../DATASET.md)*
