# OICWS/Coscribe

⭐ 113 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/OICWS/Coscribe) · [官网](https://oicws.github.io/Coscribe/) · 个人维护

**面向非技术用户的本地 Office 文档 AI 助手**

运行在本地 Windows 上的办公助手：通过对话创建与编辑 Word、Excel、PowerPoint 及 PDF 文件，生成原生图表、公式、批注与修订，并由只读工具的 reviewer 校验产物。支持浏览器自动化、可保存为定时/事件触发的工作流，提供手动到自主的多级权限模式与审计日志。桌面版免安装解压即用，需自行配置模型 API key；也可通过 MCP server 供其他 agent 调用。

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

- 生成真实 .docx/.xlsx/.pptx，渲染逐页检查产物
- 独立 reviewer 校验文档与脚本返回的一致性
- 内置浏览器可代填表单、保存 CSV，验证码交还用户
- MCP server 供 Claude Code、Codex 等 agent 调用

## 适用场景

- 不写代码生成带图表和公式的报表与幻灯片
- 把重复性办公流程存成定时或事件触发的工作流
- 让 AI 操作浏览器完成填表和数据整理

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local assistant for office work that checks what it makes.
> L6: Word, Excel, PowerPoint and PDF files, the web and your tools, on your own computer with only a model API key.
> L65:  Real <code>.docx</code>, <code>.xlsx</code> and <code>.pptx</code> with native charts, computed formulas, tracked 

## 星数曲线

```mermaid
xychart-beta
    title "OICWS/Coscribe 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 32 --> 120
    line [39, 40, 41, 59, 61, 82, 108, 110, 111, 112, 113, 113]
```

2026-11-22 39 → 2026-12-21 113（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4943ec23bac5` · [字段定义](../../DATASET.md)*
