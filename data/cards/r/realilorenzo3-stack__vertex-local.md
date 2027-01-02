# realilorenzo3-stack/vertex-local

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/realilorenzo3-stack/vertex-local) · 个人维护 · 中文 README

**在普通 PC 和 Mac 上本地运行大模型并做编程代理**

Vertex 是自带推理引擎的本地 AI 代理与聊天应用：在 8 GB 显卡或 MacBook Air 上运行 GGUF 开源模型，提供窗口、浏览器与终端三种界面（英语/意大利语）。代理围绕小上下文窗口设计，可读取/搜索/编辑文件并运行命令，读取 PDF/Office/图片，提供可选的 MCP 连接与 OpenAI 兼容端点。Windows 提供安装包与免安装 zip，macOS 提供 dmg；从源码运行需 Node 24+。自称早期测试版，仅在一台 PC 和一台 Mac 上长期使用过；AMD/Intel 显卡与 Intel Mac 尚不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自带推理引擎，基于对 llama.cpp 的补丁构建，无需另行安装运行时
- 文件夹级代理：读写文件、运行命令、每行变更可见且可撤销
- 上下文约束机制：开放项目时系统提示仅 375–941 tokens，窗口满时自动压缩
- 支持从本机添加已有 GGUF 模型（含分卷与 mmproj），模型对话不外发数据

## 适用场景

- 在没有大显存的家用电脑上本地跑 20–70 GB 的开源模型
- 让代理修 bug、跑测试并逐行检查改动
- 在无网络条件下处理本地文档与代码（关闭联网搜索）

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L3: An AI agent and chat for the computer you already have. Vertex runs large open models on an ordinary 8 GB graphics c
> L61: - **Works on a folder**: reads, searches, edits and runs commands. It asks first, shows every changed line, and can

## 星数曲线

```mermaid
xychart-beta
    title "realilorenzo3-stack/vertex-local 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8afa784b05d7` · [字段定义](../../DATASET.md)*
