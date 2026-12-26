# crispens/fanqiecli

⭐ 966 · PowerShell · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/crispens/fanqiecli) · [官网](https://fanqiecli.com) · 个人维护 · 中文 README

**番茄小说网页阅读器与单文件 CLI，可挂载给 AI Agent**

面向网文读者与自动化使用者：提供在线书城/沉浸阅读器（fanqiecli.com）与零依赖单文件 CLI `fanqie`，支持搜书、查目录、24 线程并发下载整本或区间 TXT，含 `./fq_cache` 章节级断点续传与 `--json` 管道输出。CLI 内嵌 `SKILL.md`，一条命令可挂载到 Claude Code、Codex、Cursor、Antigravity 等 Agent 目录；自研 Agent 可复用 examples 中的 Function Calling 封装。核心协议实现保存在私有仓库，本仓库只含安装脚本、Skill 与示例文档。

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

- 跨平台单文件二进制 CLI，免 Python/pip，安装时校验 SHA256
- 24 并发下载与章节级 `./fq_cache` 断点续传
- 内嵌 SKILL.md，一键挂载 5 类 Agent 目录
- 原生 `--json` 输出，附 Shell/Python/Agent 集成示例

## 适用场景

- 把长篇网文整本或按区间导出为 UTF-8 TXT 离线阅读
- 在 Claude Code/Cursor 等助手中用自然语言搜书、读章节、导出 TXT
- 用脚本通过 --json 管道把书籍元数据与正文接入自动化工作流

## 场景标签

 · 领域:内容获取/阅读工具

## 证据(README 行号)

> L5: **番茄小说下载器 & 免费在线阅读器** —— 网页书城阅读器 + 免依赖跨平台单文件 CLI + AI Agent 原生 Skill。
> L44: |AI 助手看不到书单和章节内容，需要手动复制粘贴|内置标准 `SKILL.md`，一行命令接入 Claude Code / Codex / Cursor / Antigravity|
> L87: `fanqie` 二进制内置了标准化的 `skills/fanqie-cli/SKILL.md`。安装 CLI 后，只需一行命令即可将其挂载到主流 AI 编程助手，之后直接用自然语言让 Agent 搜书、查目录、读章节或导出区间 

## 星数曲线

```mermaid
xychart-beta
    title "crispens/fanqiecli 星数(近 12 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 1054
    line [86, 271, 135, 371, 462, 521, 583, 611, 688, 792, 898, 966]
```

2026-12-14 86 → 2026-12-26 966（+880）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1b5d9261dd0a` · [字段定义](../../DATASET.md)*
