# OICWS/Coscribe

⭐ 113 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/OICWS/Coscribe) · [官网](https://oicws.github.io/Coscribe/) · 个人维护 · 中文 README

**本地办公 AI 助手：生成并自检 Word/Excel/PPT/PDF 文件**

运行在用户本地电脑的办公 Agent 应用，直接操作原生 .docx/.xlsx/.pptx 与 PDF：生成图表、公式、修订与批注，并对产出文件逐页渲染自检；带独立只读审阅 agent、子任务拆分、可保存为定时/事件触发的工作流，以及 AI 可操控的内置浏览器。Windows 提供免安装便携版，也可源码运行 Web UI；模型通过 API key 接入，数据留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成原生 .docx/.xlsx/.pptx（图表、公式、修订、批注）并渲染自检
- 只读审阅 agent 核对文档与脚本返回结果，大任务拆分给子 agent
- 可保存为定时/文件/事件触发的工作流，含审计日志与权限模式
- MCP server 形式对外暴露 PDF 阅读引擎，供其他 agent 调用

## 适用场景

- 让 AI 帮我写周报、做销售数据工作簿和幻灯片
- 把重复的文档整理流程存成定时任务自动跑
- 让 AI 操作浏览器填表、保存表格为 CSV，登录时交还给我

## 场景标签

`AI 助手` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local assistant for office work that checks what it makes.
> L64:  ✅ Checks its own work

## 星数曲线

```mermaid
xychart-beta
    title "OICWS/Coscribe 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 31 --> 120
    line [38, 39, 40, 41, 59, 61, 82, 108, 110, 111, 112, 113, 113]
```

2026-11-19 38 → 2026-12-18 113（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e00b7b895bb0` · [字段定义](../../DATASET.md)*
