# crynta/terax-ai

⭐ 9,531 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/crynta/terax-ai) · [官网](https://terax.app) · 组织维护 · 中文 README

**终端优先的轻量 AI 开发环境：终端+编辑器+Agent 面板**

基于 Tauri 2 + Rust 与 Solid 构建的桌面应用，磁盘占用约 7-8 MB，提供原生 PTY 终端（libghostty-vt，WebGPU 渲染并回退 WebGL）、CodeMirror 6 代码编辑器、Git 图形化源码管理、文件浏览器与本地开发服务器预览。AI 部分以侧面板形式提供：BYOK 接入多家云端模型或本地端点，Agent 支持计划、子代理、项目记忆与带审批门控的文件/bash 工具，可在终端中启动并查看 Claude Code。密钥经 OS keychain 存储，无遥测、无账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入 9 家云端提供商及任意 OpenAI 兼容端点，本地支持 LM Studio/MLX/Ollama
- Agentic 工作流：计划模式、子代理、TERAX.md 项目记忆、审批门控的文件与 bash 工具
- 原生 PTY 终端配 WebGPU 渲染（WebGL 回退）与分屏布局
- 内置代码编辑器、Git 提交图、文件浏览器与本地 dev server 预览

## 适用场景

- 在终端为主的工作流中让 AI 代理读写和修改项目文件
- 用自带 API key 或本地模型在编辑器内做内联补全与 hunk 级差异审查
- 管理 Git 分支、历史提交图并预览本地开发服务器
- 在终端里编排 Claude Code 并通过审批工具下发后续任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L30: Terax is a lightweight, OSS terminal-first AI-native development environment (ADE) built on Tauri 2 + Rust and Soli
> L95: - **Agentic workflow:** plans, sub-agents, project memory via `TERAX.md`, file read / write / edit / multi-edit / g

## 星数曲线

```mermaid
xychart-beta
    title "crynta/terax-ai 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 9484 --> 9535
    line [9488, 9491, 9495, 9499, 9503, 9497, 9499, 9502, 9507, 9505, 9507, 9509, 9508, 9515, 9517, 9516, 9520, 9517, 9519, 9521, 9519, 9522, 9525, 9527, 9530, 9531]
```

2026-11-24 9,488 → 2026-12-23 9,531（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7d5a56fb954c` · [字段定义](../../DATASET.md)*
