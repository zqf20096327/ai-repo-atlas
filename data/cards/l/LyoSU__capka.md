# LyoSU/capka

⭐ 55 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/LyoSU/capka) · [官网](https://capka.app) · 个人维护

**自托管的 AI agent 沙箱：交任务收成品文件**

在自有服务器上运行的开源 AI coworker 平台：用户上传文件并下达任务，agent 在每个会话/项目独立的 Linux 沙箱容器内执行（含 Python、Node、FFmpeg、LibreOffice、Playwright 等），返回报告、表格、转换文档或补丁等文件产出。任务以队列作业运行并逐步保存，浏览器关闭或断连后可恢复。面向非开发者用户与小团队：管理员统一配置 provider 密钥、模型、MCP 连接器与安全策略，多用户注册默认关闭，支持 gVisor 加固隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个会话/项目独立 Linux 沙箱与文件存储，队列作业断线可恢复
- 沙箱内置 Python、Node、FFmpeg、LibreOffice、pandoc、Playwright/Chromium、OCR 工具
- 管理面板集中管理用户、模型、MCP、技能、策略与用量
- 可选 gVisor 内核级沙箱隔离与 Docker rootless 部署

## 适用场景

- 把五份销售导出文件合并成 PDF 报告和 Excel 工作簿
- 文件整理清洗、文档格式转换等重复性办公任务
- 在上传/下载的文件上做研究并产出报告
- 团队共享一个自托管实例而不必了解 provider 与密钥

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9:  Self-hosted AI coworker. Give it the work, get the finished files.
> L17: You hand Capka a task and some files, and it hands back the finished thing: a
> L35: 2. Each chat (or each project, for chats inside one) gets its own Linux sandbox and file storage

## 星数曲线

```mermaid
xychart-beta
    title "LyoSU/capka 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-12-04 54 → 2027-01-02 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `f980fe863332` · [字段定义](../../DATASET.md)*
