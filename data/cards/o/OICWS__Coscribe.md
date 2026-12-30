# OICWS/Coscribe

⭐ 115 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/OICWS/Coscribe) · [官网](https://oicws.github.io/Coscribe/) · 个人维护 · 中文 README

**面向非技术用户的本地办公 AI 助手：可靠生成、编辑与校验 Office 文档**

运行在用户 PC 上的办公代理助手，可创建真实格式的 .docx/.xlsx/.pptx 文件并对 PDF 重排扩展；内置独立只读校对代理核对文档内容与脚本输出，大任务拆分子代理。支持托管 API 或 Ollama/LM Studio 本地模型，带可控权限模式、审计日志与可定时/事件触发的工作流。Windows 提供便携版桌面应用，也可从源码以 Web UI 运行，另提供供其他 agent 调用的 MCP 服务器。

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

- 独立只读 reviewer 代理核对文档与脚本返回结果，报告未能执行的检查
- 自研浏览器面板：填表、转存 CSV、验证码交还用户接管
- 重复工作可保存为定时/事件触发的工作流，从固定步骤到自治运行
- 提供 MCP 服务器，使外部 agent 可读 PDF、检查演示文稿并构建 PPT

## 适用场景

- 让 AI 帮我生成和修改 Word/Excel/PPT 文档，无需自己写公式排版
- 在本地跑模型处理公司敏感文档，数据不出电脑
- 把每周重复的报表工作保存成定时任务自动执行
- 让 Claude Code 等编码代理调用它的 PPT 与 Dashboard 插件

## 场景标签

`AI 助手` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local assistant for office work that checks what it makes.
> L96:  🔌 Your models
> L97:  Anthropic, OpenAI and Gemini directly, any OpenAI-compatible API or Azure OpenAI, with presets for DeepSeek, Kimi,

## 星数曲线

```mermaid
xychart-beta
    title "OICWS/Coscribe 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 33 --> 122
    line [40, 41, 59, 61, 82, 108, 110, 111, 112, 113, 114, 115, 114, 115]
```

2026-12-01 40 → 2026-12-30 115（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `715d2c0db3f8` · [字段定义](../../DATASET.md)*
