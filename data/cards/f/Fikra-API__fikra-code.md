# Fikra-API/fikra-code

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Fikra-API/fikra-code) · [官网](https://fikraapi.co.ke/code) · 组织维护

**面向低端笔记本和弱网环境的命令行编程 Agent**

基于 OpenAI Codex CLI（Apache-2.0）衍生的 Rust 命令行编程 Agent，读取项目、运行命令、编辑文件并汇报结果，设计目标是低端笔记本与不稳定网络下的可用性（可断点续传安装器、流式响应）。默认模型提供方为 Fikra API，提供 Free 到 Team 多档订阅，Free 档含每日免费额度，肯尼亚地区支持 M-Pesa 支付。内置 /pr、/issue、/kaggle、/colab 等命令，支持多模型切换与 GitHub/Kaggle/Colab 集成。默认关闭遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取项目、运行命令、编辑文件的 CLI 编程 Agent，Rust 实现
- 面向低端硬件与弱网：可断点续传安装、流式响应、默认无遥测
- 内置 /pr、/issue、/kaggle、/colab 等工作流命令
- 多档订阅计划，肯尼亚地区支持 M-Pesa 支付

## 适用场景

- 在老旧笔记本上运行编程助手完成修测试、重构等任务
- 网络不稳定环境下使用断点续传安装与流式输出
- 一条命令完成提交、开分支修 issue 并创建 GitHub PR
- 下载 Kaggle 数据集并生成起始 notebook

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: Fikra Code is a small command-line coding agent. It reads a project, runs commands, edits files and reports back. I
> L137: Fikra Code is based on OpenAI Codex CLI, licensed under the Apache License 2.0. See LICENSE and NOTICE.

## 星数曲线

```mermaid
xychart-beta
    title "Fikra-API/fikra-code 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-14 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `60ab2e30d89d` · [字段定义](../../DATASET.md)*
