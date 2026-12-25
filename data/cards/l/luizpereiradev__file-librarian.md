# luizpereiradev/file-librarian

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/luizpereiradev/file-librarian) · 个人维护

**macOS 下载文件夹自动整理 CLI：AI 命名分类，代码执行移动**

面向 macOS（Apple silicon）的下载文件夹整理工具：每天或文件到达时，AI 读取新文件片段后决定分类与文件名，确定性代码执行移动，每步写入日志可整体撤销。不确定的文件进入本地 review 页面等待用户一键确认；含凭据/密钥名文件原地保留不外发。默认可运行无 AI 的 by-type 模式；接 AI 后默认每次运行费用上限 US$1，支持 Ollama 全本地运行。提供 Homebrew 安装、菜单栏常驻、flib ui 本地页面、语义搜索与 MCP 服务器。状态为 v0.1.0 预发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 只做决策、确定性代码执行移动，全程日志可撤销、不删除不覆盖
- Ollama 全本地运行则数据不出机，云端路径发送前征询且上限 US$1/次
- 凭据或含密钥文件原地保留、永不发送
- flib mcp 提供 MCP 接口，Claude 可只读查询文件路径与描述

## 适用场景

- 自动整理 macOS 下载文件夹里的收据、合同、笔记、安装包
- 敏感环境下用 Ollama 在本机完成分类不外传数据
- 通过 Claude 对话查询某个文件放在哪里
- AI 拿不准的文件集中到 review 页面批量人工确认

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: An AI reads each new file and picks its folder and name. Plain code moves it.
> L34: **No API key needed to start.** Choose `by-type` when `flib init` asks: files are
> L103: The AI only decides; deterministic code moves files.

## 星数曲线

```mermaid
xychart-beta
    title "luizpereiradev/file-librarian 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a3ef3ee78176` · [字段定义](../../DATASET.md)*
