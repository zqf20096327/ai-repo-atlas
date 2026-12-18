# OICWS/Coscribe

⭐ 113 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/OICWS/Coscribe) · [官网](https://oicws.github.io/Coscribe/) · 个人维护 · 中文 README

**面向非技术用户的本地 Office 文档 AI 助手**

运行在用户自己电脑上的办公助手：通过对话创建、编辑并校验 Word/Excel/PowerPoint/PDF 文件，生成原生图表、公式、修订与批注，并渲染文档页面让模型自查产出。带独立只读 reviewer、子代理拆分任务、内置浏览器执行表单操作、可定时/事件触发的工作流，以及五级权限模式与审计日志。Windows 提供免安装便携版，也可从源码以 Web UI 运行，另提供 MCP server 供其他 agent 调用。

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

- 生成原生 .docx/.xlsx/.pptx，渲染页面供模型自查
- 只读 reviewer 校验文档与脚本实际返回是否一致
- AI 可操作的内置浏览器，验证码与登录交还用户
- MCP server 支持其他 agent 读取/校验/生成文档

## 适用场景

- 让 AI 帮我制作和修改 Word 报告、PPT 与 Excel 表格
- 把重复性办公流程保存为定时执行的工作流
- 让 AI 用我的登录状态在浏览器里填表、导出数据

## 场景标签

`AI 助手` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local assistant for office work that checks what it makes.
> L64:  📄 Office documents done properly
> L82:  🔌 Your models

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `26f3eaa0f5b3` · [字段定义](../../DATASET.md)*
