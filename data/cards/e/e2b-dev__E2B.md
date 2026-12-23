# e2b-dev/E2B

⭐ 15,333 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/e2b-dev/E2B) · [官网](https://docs.e2b.dev/?utm_source=github&utm_medium=referral&utm_campaign=repo_website&utm_content=e2b) · 组织维护

**为 AI agent 提供云端安全沙箱，运行生成的代码**

E2B 是开源基础设施，在云端安全隔离沙箱中运行 AI 生成的代码，通过 JavaScript 或 Python SDK 创建并控制沙箱。提供三个 SDK：核心沙箱 SDK（执行命令）、Code Interpreter SDK（runCode 执行代码并获取结果）、Desktop SDK（鼠标、键盘、截图、桌面流等计算机操作 API）。使用需注册获取 API key 并设置环境变量；支持通过 Terraform 自托管部署到自有云环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.4 天,年发版 100,60 位贡献者
- 涨星:近 1 天 **+29**(自 20261016 起算)
- 安装:npm 包 `e2b` 月下载 8,278,226
- 平台:LINUX · 协议:—

## 能力要点

- 云端隔离沙箱中运行 AI 生成的代码
- JavaScript 与 Python 双 SDK，另有 Code Interpreter 与 Desktop 扩展 SDK
- Desktop SDK 提供鼠标、键盘、截图与应用流 API
- 支持 Terraform 自托管，支持 AWS/GCP/Azure/Linux

## 适用场景

- 为 agent 提供安全的代码执行环境
- 让 LLM 生成的 Python/JS 代码在沙箱中运行并取回结果
- agent 的计算机使用场景：操控浏览器、截屏等
- 在自有云基础设施上部署沙箱运行时

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: E2B is an open-source infrastructure that allows you to run AI-generated code in secure isolated sandboxes in the c
> L99: Read the embed deployment guide to learn how to set up the E2B runtime on your own. The infrastructure is deployed 

## 星数曲线

```mermaid
xychart-beta
    title "e2b-dev/E2B 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 14931 --> 15369
    line [14967, 14984, 15015, 15032, 15042, 15048, 15064, 15081, 15102, 15120, 15134, 15143, 15151, 15164, 15195, 15205, 15212, 15220, 15234, 15249, 15262, 15280, 15290, 15297, 15306, 15323, 15333]
```

2026-11-24 14,967 → 2026-12-23 15,333（+366）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-18 · 置信度 high · 依据 README sha `3f76b95304af` · [字段定义](../../DATASET.md)*
