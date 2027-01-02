# GGUFloader/jynuu

⭐ 5 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/GGUFloader/jynuu) · [官网](https://jynuu.github.io/) · 组织维护

**本地优先的桌面 AI agent：运行 Qwen 模型编写代码并生成 Office 文档**

以单一 Rust 工作区实现的桌面应用（Leptos UI + Tauri 外壳 + axum 后端），围绕 Qwen4 35B A3B 单一模型构建。模型通过未修改的 llama.cpp `llama-server` 子进程以 HTTP/SSE 驱动；agent 以模型主导的工具循环在沙盒工作区内读取、编辑、测试源码、运行 git，并直接生成 OOXML 格式的 .pptx/.docx/.xlsx 与 PDF。46 个工具位于四层审批门后，shell 与变更类 git 调用需批准，每步伴随验收检查与运行报告。模型权重约 33 GB 需另行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 锁定单一模型 Qwen4 35B A3B，经 stock llama-server 子进程运行
- 46 个沙盒工具与四层审批门，shell/变更类 git 需批准并展示 diff
- 代码预设：outline/patch/测试运行/回滚备份（_backups/）
- 直接写出 .pptx/.docx/.xlsx（OOXML）并打印为 PDF

## 适用场景

- 在本机文件夹内让 agent 读取、重构并测试源码
- 本地生成 Word、Excel、PPT 文档而不上传数据
- 无 GPU 机器上以 CPU 模式或 mock 模式运行试用

## 场景标签

`编码 Agent` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L5: A local-first desktop agent, built for exactly one model: **Qwen4 35B A3B**
> L7: edits, refactors, builds and tests source code, runs git, and builds `.pptx`,
> L11: This repository is the whole app: a Rust workspace, a Leptos UI, a Tauri shell

## 星数曲线

```mermaid
xychart-beta
    title "GGUFloader/jynuu 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-25 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dd3a35121c2e` · [字段定义](../../DATASET.md)*
