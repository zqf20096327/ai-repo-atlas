# OICWS/Coscribe

⭐ 115 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/OICWS/Coscribe) · [官网](https://oicws.github.io/Coscribe/) · 个人维护 · 中文 README

**面向非技术用户的本地 Office 文档代理助手**

Windows 桌面应用（可源码运行 web UI），以 agent 工作流创建、编辑并校验 .docx/.xlsx/.pptx 与 PDF：生成原生图表、公式、批注，并由只读 reviewer 子代理核对产出。支持托管 API 或本地模型推理，附带可控浏览器、可定时/事件触发的工作流、Artifacts 面板与审计日志。另提供独立 MCP 服务器供其他 agent 调用文档能力。以 MIT 许可发布，基准分数在 README 中随测量方法一并公布。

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

- 创建真实 .docx/.xlsx/.pptx，含图表、公式、修订与批注
- 只读 reviewer 检查文档与脚本实际返回是否一致
- 支持托管 API 与 Ollama/LM Studio 本地模型
- 独立 MCP 服务器使其他 agent 可读 PDF、校验与生成 PPT

## 适用场景

- 让 AI 直接产出并自检 Word/Excel/PPT 文档
- 把重复性办公流程保存为定时或事件触发的工作流
- 通过浏览器面板让 AI 代为填表、整理文件并保存 CSV
- 让 Claude Code/Codex 等其他 agent 调用文档生成与校验能力

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local assistant for office work that checks what it makes.
> L96:  🔌 Your models
> L69: The standalone Coscribe MCP server lets other

## 星数曲线

```mermaid
xychart-beta
    title "OICWS/Coscribe 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-26"]
    y-axis "stars" 33 --> 122
    line [40, 41, 59, 61, 82, 108, 110, 111, 112, 113, 114, 115]
```

2026-11-27 40 → 2026-12-26 115（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ab33f650cee7` · [字段定义](../../DATASET.md)*
