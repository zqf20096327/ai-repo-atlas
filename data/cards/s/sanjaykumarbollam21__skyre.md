# sanjaykumarbollam21/skyre

⭐ 4 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/sanjaykumarbollam21/skyre) · 个人维护

**开发者的本地工作区 AI 编码助手：审批门控改代码**

基于 LangGraph/LangChain 构建的本地 AI 软件工程助手，通过 Rich CLI 与 localhost FastAPI 服务提供交互。文件操作限定在选定工作区内，风险操作需人工逐项审批，改动提供 diff 预览并经 Pyright/Ruff/pytest 验证；SQLite 检查点支持会话恢复，SHA-256 校验的回滚可撤销改动。默认接入 Google Gemini，可选 BYOK 配置其他厂商密钥。需 Python 3.13+、PowerShell 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区限定文件工具与只读 Git 检查（status/diff/log）
- 依赖感知的计划工具与人工审批门控的终端执行
- Pyright/Ruff 静态验证、pytest 验证与 SHA-256 回滚
- SQLite 检查点跨重启恢复，运行时 /provider /model 切换

## 适用场景

- 本地修复失败测试时逐项审批 AI 提出的代码改动
- 需要 diff 预览与验证后再提交的仓库重构
- 跨会话恢复长任务并通过 /trace 检查执行过程

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: **Skyre** is a personal, workspace-scoped AI software engineering assistant built with **LangGraph**, **LangChain**
> L12: Designed for developers who want local AI coding assistance without sacrificing explicit control, Skyre combines re
> L14: Skyre is available through an interactive **Rich CLI** and a **localhost FastAPI service**.

## 星数曲线

```mermaid
xychart-beta
    title "sanjaykumarbollam21/skyre 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-24 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `89a60975113e` · [字段定义](../../DATASET.md)*
