# crispens/fanqiecli

⭐ 371 · Shell · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/crispens/fanqiecli) · [官网](https://fanqiecli.com) · 个人维护 · 中文 README

**番茄小说的网页阅读器、单文件下载 CLI 与 AI Agent 技能**

面向网文读者与 AI Agent 用户，提供三个入口：浏览器在线书城（搜书、沉浸阅读、整本导出）、跨平台单文件 CLI `fanqie`（24 线程并发下载、章节级缓存断点续传、`--json` 管道输出），以及内嵌的 `SKILL.md`，可用一行命令挂载到 Claude Code / Codex / Cursor / Antigravity 等编程助手目录。仓库定位为展示与分发仓库，核心协议实现与服务端源码在私有仓库维护；文档采用 CC BY-NC 4.0，脚本示例采用 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖单文件 CLI，免 Python/pip，macOS/Linux/Windows 预编译并校验 SHA256
- 24 并发下载 + `./fq_cache` 章节级断点续传，实测 4052 章整本下载
- 内置 `SKILL.md`，`fanqie skill --install` 一行挂载到 5 类 Agent 目录
- `--json` 结构化输出与 Shell/Python/Agent 集成示例脚本

## 适用场景

- 在浏览器里在线阅读番茄小说并整本导出 TXT 离线看
- 在终端批量下载超长篇并断网后续传
- 让 Claude Code / Cursor 等 Agent 用自然语言搜书、查目录、导出章节

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **番茄小说下载器 & 免费在线阅读器** —— 网页书城阅读器 + 免依赖跨平台单文件 CLI + AI Agent 原生 Skill。
> L85: `fanqie` 二进制内置了标准化的 `skills/fanqie-cli/SKILL.md`。安装 CLI 后，只需一行命令即可将其挂载到主流 AI 编程助手，之后直接用自然语言让 Agent 搜书、查目录、读章节或导出区间 
> L108: |跨平台单文件 CLI|独立编译可执行文件（免 Python / pip），支持 macOS / Linux / Windows，原生 `--json` 管道输出与 `--pick` 交互下载|

## 星数曲线

```mermaid
xychart-beta
    title "crispens/fanqiecli 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 68 --> 289
    line [86, 271, 135]
```

2026-12-14 86 → 2026-12-17 135（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `21629ff1e0ab` · [字段定义](../../DATASET.md)*
