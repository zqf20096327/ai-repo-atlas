# crispens/fanqiecli

⭐ 135 · Shell · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/crispens/fanqiecli) · [官网](https://fanqiecli.com) · 个人维护 · 中文 README

**给网文读者与 AI Agent 用户的番茄小说阅读下载 CLI 与网页**

面向番茄小说的第三方阅读与批量下载工具，提供三种形态：浏览器网页阅读器、免依赖单文件跨平台 CLI（macOS/Linux/Windows，自动校验 SHA256）、以及内嵌 SKILL.md 的 AI Agent 集成。CLI 支持按书名/作者搜索、查看分章目录、24 线程并发导出整本或区间 TXT，章节级本地缓存实现断点续传，原生 --json 管道输出；一行命令可将 Skill 挂载到 Claude Code / Codex / Cursor / Antigravity。核心协议与服务端源码在私有仓库，本仓库仅含安装脚本、Skill 与示例。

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

- 单文件跨平台 CLI，免 Python/pip，--json 管道输出
- 24 线程并发下载与章节级 ./fq_cache 断点续传
- 内嵌 SKILL.md 一键挂载 5 个 Agent 目录
- Web 端沉浸阅读器与 SSE 实时导出进度

## 适用场景

- 把长篇网文整本或按章节区间导出为 UTF-8 TXT 离线阅读
- 让 Claude Code/Cursor 等 Agent 用自然语言搜书、查目录、导出章节
- 在 Shell/Python 脚本中通过 --json 管道自动化调用
- 浏览器中直接沉浸阅读番茄小说书城内容

## 场景标签

 · 领域:内容下载/阅读工具

## 证据(README 行号)

> L5: **番茄小说全平台阅读与批量下载工具** —— 在线书城阅读器 + 免依赖跨平台单文件 CLI + AI Agent 原生 Skill。
> L107: |并发下载与续传|Web 端 SSE 实时进度推送导出 TXT；CLI 支持 24 线程并发、整本或 `--start`/`--end` 区间下载，章节级 `./fq_cache` 断点续传|
> L109: |AI Agent 生态|内嵌 `SKILL.md` 一键挂载 5 大 Agent 目录；Web 端每本书与每一章均支持「导入 Agent」一键生成上下文提示词|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `0c96c2398526` · [字段定义](../../DATASET.md)*
