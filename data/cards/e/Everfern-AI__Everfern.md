# Everfern-AI/Everfern

⭐ 107 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Everfern-AI/Everfern) · [官网](https://everfern.app) · 组织维护

**本地运行的桌面 AI 代理：像人一样操作电脑完成任意任务**

基于 Electron（Next.js 前端）的桌面 AI 代理，用户以自然语言下达指令，代理规划步骤并执行：控制屏幕点击输入、通过内置浏览器代理 Navis 操作网页、读写 PDF/Word/Excel/PowerPoint/CSV、管理文件、执行代码任务。机制上含运行时自生成工具（需人工审批）、技能沉淀、失败自动回滚重试、多代理辩论与持久记忆；shell 命令在隔离 Linux VM 中运行，数据保留在本地。支持接入 Ollama、LM Studio、llama.cpp 及多家云端模型；Windows/macOS/Linux 提供预构建安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Computer Use：直接操控任意桌面应用，无需集成
- 内置浏览器代理 Navis：填表、抓取数据、驱动 Web 应用
- 运行时自我编译新工具，激活前需人工审批
- 沙箱执行：shell 命令运行于隔离 Linux VM

## 适用场景

- 用自然语言让代理整理文件、汇总 PDF
- 让代理操作浏览器完成调研并生成汇总
- 让代理在 VS Code 中执行代码重构任务
- 通过工作流构建器定时自动化重复操作

## 场景标签

`GUI 自动化` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: EverFern is a desktop AI agent that uses your computer the way you would — clicking buttons, navigating apps, filli
> L41: - 🖥️ **Computer Use** — sees your screen, clicks, types, and drives any desktop app like a human would. No integrat
> L54: Run fully offline with **Ollama**, **LM Studio**, or **llama.cpp**, or connect to **OpenAI, Anthropic, DeepSeek, Ge

## 星数曲线

```mermaid
xychart-beta
    title "Everfern-AI/Everfern 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-29", "2026-12-01"]
    y-axis "stars" 94 --> 108
    line [95, 97, 96, 97, 98, 95, 100, 101, 103, 104, 105, 107, 107]
```

2026-10-29 95 → 2026-12-01 107（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f8d7062f10e4` · [字段定义](../../DATASET.md)*
