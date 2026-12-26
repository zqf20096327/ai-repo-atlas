# bigduu/Bodhi-AI

⭐ 21 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bigduu/Bodhi-AI) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**面向项目开发者的开源桌面 AI agent，读取文件并执行修改**

基于 Tauri 的桌面端 Bodhi agent 外壳：用户选定项目文件夹与模型后，可让 agent 读取文件、运行命令或修改代码，并在聊天界面审查其工具调用与审批请求；负责 Bamboo 运行时的启动/复用与健康检查，打包版可打开 Bamboo 托管的 Lotus Next UI。提供 macOS（Apple Silicon, macOS 13.5+）、Windows（x64/ARM64）、Linux（x64/ARM64）安装包，也支持终端脚本与 Homebrew tap 安装；会话保存在本地计算机上。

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

- 选文件夹和模型即可让 agent 读文件、跑命令、改代码
- 聊天界面审查工具调用与审批
- 会话本地保存，local-first 设计
- 支持 Homebrew tap 安装与下载源/代理切换

## 适用场景

- 让 agent 读取项目 README 并找出测试命令
- 在桌面端审查 agent 的每一步工具调用
- 用本地模型在个人项目上运行自动化任务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: Bodhi is an open-source desktop agent for your projects. Pick a folder and a model, then ask it to read files, run c
> L15: The release has installers for Apple Silicon Macs (macOS 13.5+), Windows x64 and ARM64, and Linux x64 and ARM64.

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bodhi-AI 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fc5fb544b8b0` · [字段定义](../../DATASET.md)*
