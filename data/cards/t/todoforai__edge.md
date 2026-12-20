# todoforai/edge

⭐ 86 · TypeScript · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/todoforai/edge) · [官网](https://todofor.ai) · 组织维护

**将本地机器接入 TODO for AI 服务器的连接器，供 agent 执行本地操作**

TODO for AI 的本地 Web 连接器：将用户机器接入 TODO for AI 服务器，为其中的 TODO 提供本地 shell、文件系统与浏览器访问能力。功能覆盖流式 shell 执行（含 PTY）、文件读写搜索、DOCX/XLSX/PDF 编辑、git 感知的文件变更跟踪、自动配置 Python venv/Node.js 包等运行时，以及按需安装 gh、rg 等 CLI 工具。首次运行通过浏览器设备流登录，凭证存于平台凭证存储。README 声明不再提供下载，仅保留给既有安装与开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 shell 执行（PTY、中断、stdin）与文件系统读写搜索
- DOCX/XLSX/PDF 文档读取与编辑
- 自动配置 Python venv、Node.js 包与原生二进制运行时
- 通过浏览器扩展以 CDP 驱动用户自己的浏览器

## 适用场景

- 让 TODO for AI 的 agent 在本地执行 shell 命令与文件操作
- agent 编辑本地 DOCX/XLSX 文档
- 通过浏览器扩展让 agent 操作用户浏览器

## 场景标签

`浏览器自动化` `编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: The **Web connector** for TODO for AI — connects your machine to the TODO for AI server and gives TODOs shell, file,
> L5: > **Edge is no longer offered as a download.** To connect your computer to TODO for AI, use the Bridge or one of the

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/edge 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-20"]
    y-axis "stars" 84 --> 88
    line [87, 86, 85, 86, 86]
```

2026-11-21 87 → 2026-12-20 86（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `f932b6906c55` · [字段定义](../../DATASET.md)*
