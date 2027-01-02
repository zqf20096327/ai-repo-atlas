# crispens/fanqiecli

⭐ 1,001 · PowerShell · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/crispens/fanqiecli) · [官网](https://fanqiecli.com) · 个人维护 · 中文 README

**番茄小说下载器与在线阅读器，单文件 CLI 并可挂载为 AI Agent 技能**

fanqiecli 提供三种使用形态：浏览器访问的在线书城与沉浸阅读器、免依赖的跨平台单文件二进制 CLI（搜书、查目录、24 线程并发下载、区间导出 UTF-8 TXT、./fq_cache 章节级断点续传、--json 管道输出），以及内置 SKILL.md 的一行命令挂载到 Claude Code / Codex / Cursor / Antigravity 等 Agent。安装脚本自动校验 SHA256；匿名使用统计默认开启但可关闭。核心协议客户端与服务端源码在私有仓库，本仓库仅含安装脚本、Skill、示例与文档。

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

- 单文件二进制 CLI，免 Python/pip，覆盖 macOS/Linux/Windows
- 24 并发下载与 ./fq_cache 章节级断点续传，--json 管道输出
- 内置 SKILL.md，fanqie skill --install 一行挂载 5 类 Agent 目录
- Web 端每本书/每章支持「导入 Agent」生成上下文提示词

## 适用场景

- 在终端离线并发下载整本网文为 TXT
- 浏览器在线沉浸阅读番茄小说
- 让 Claude Code / Cursor 等 Agent 用自然语言搜书、读章节、导出区间
- 在自研 Agent 中通过 examples 脚本做 Function Calling 集成

## 场景标签

 · 领域:内容下载/阅读工具

## 证据(README 行号)

> L5: **番茄小说下载器 & 免费在线阅读器** —— 网页书城阅读器 + 免依赖跨平台单文件 CLI + AI Agent 原生 Skill。
> L89: `fanqie` 二进制内置了标准化的 `skills/fanqie-cli/SKILL.md`。安装 CLI 后，只需一行命令即可将其挂载到主流 AI 编程助手，之后直接用自然语言让 Agent 搜书、查目录、读章节或导出区间 
> L112: |并发下载与续传|Web 端 SSE 实时进度推送导出 TXT；CLI 支持 24 线程并发、整本或 `--start`/`--end` 区间下载，章节级 `./fq_cache` 断点续传|

## 星数曲线

```mermaid
xychart-beta
    title "crispens/fanqiecli 星数(近 18 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1092
    line [86, 271, 135, 371, 462, 521, 583, 611, 688, 792, 898, 966, 970, 976, 990, 996, 1001, 1001]
```

2026-12-14 86 → 2027-01-02 1,001（+915）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1af843ed1fba` · [字段定义](../../DATASET.md)*
