# crispens/fanqiecli

⭐ 611 · PowerShell · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/crispens/fanqiecli) · [官网](https://fanqiecli.com) · 个人维护 · 中文 README

**番茄小说搜索下载与在线阅读的单文件 CLI，可挂载给 AI Agent**

番茄CLI 提供网页书城与单文件二进制 CLI 两条使用路径：网页端支持搜书、沉浸阅读、整本/区间导出 TXT；CLI 支持 24 线程并发下载、章节级 ./fq_cache 断点续传与 --json 管道输出。CLI 内嵌 SKILL.md，可通过 fanqie skill --install 挂载到 Claude Code / Codex / Cursor / Antigravity 等编程助手，并提供 Function Calling 封装示例。本仓库为展示与分发仓库，不含服务端与协议源码；文档与代码分别采用 CC BY-NC 4.0 与 MIT 许可。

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

- 零依赖单文件跨平台二进制（macOS/Linux/Windows），自动校验 SHA256
- 24 线程并发下载与 ./fq_cache 章节级断点续传
- 内嵌 SKILL.md，一行命令挂载 5 类 Agent 目录
- --json 管道输出，附 Shell/Python/Agent 集成示例

## 适用场景

- 把长篇网文整本或按章节区间导出为 UTF-8 TXT 离线阅读
- 在终端脚本中用 --json 输出做自动化搜书与下载
- 让 Claude Code/Codex/Cursor 等 Agent 用自然语言搜书和导出章节
- 在浏览器中直接沉浸阅读番茄小说并导出

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **番茄小说下载器 & 免费在线阅读器** —— 网页书城阅读器 + 免依赖跨平台单文件 CLI + AI Agent 原生 Skill。
> L85: `fanqie` 二进制内置了标准化的 `skills/fanqie-cli/SKILL.md`。安装 CLI 后，只需一行命令即可将其挂载到主流 AI 编程助手，之后直接用自然语言让 Agent 搜书、查目录、读章节或导出区间 
> L44: |AI 助手看不到书单和章节内容，需要手动复制粘贴|内置标准 `SKILL.md`，一行命令接入 Claude Code / Codex / Cursor / Antigravity|

## 星数曲线

```mermaid
xychart-beta
    title "crispens/fanqiecli 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 34 --> 663
    line [86, 271, 135, 371, 462, 521, 583, 611]
```

2026-12-14 86 → 2026-12-22 611（+525）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6f0b76207c08` · [字段定义](../../DATASET.md)*
