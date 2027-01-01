# OlegUshakov-pl/CRM

⭐ 14 · HTML · MIT · 推送 2026-12-16 · [GitHub](https://github.com/OlegUshakov-pl/CRM) · 个人维护

**面向小型制造/工程团队的自托管 CRM/ERP 平台**

基于 Django 6.x + Tailwind + HTMX 的自托管 CRM/ERP，覆盖项目与任务管理、公司/联系人、BOM 物料跟踪、DXF/STEP/STL 工程文件支持、集中文档存储与知识库（Articles/Gallery/Files 三区）。内置 AI 助手模块，支持多提供商（Ollama 本地及多家云 API）、CHAT/COMMANDS 两种模式、浏览器 agent、网页搜索、文件管理与写操作二次确认。提供 install.bat 一键安装脚本；SQLite 默认，多人并发建议换 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手支持 CHAT 与 COMMANDS（正则意图识别）两种模式
- 多 AI 提供商可配置，API 密钥以 AES-GCM 加密存储
- 17 个自定义应用模块，HTMX 无重载交互，全局搜索与软删除
- 项目归档自动生成编号文件夹结构，ZIP 导出/导入

## 适用场景

- 小型机加工车间管理项目、物料清单与工程图纸
- 以自然语言命令创建项目、添加任务、查找联系人
- 集中存储与分类企业参考文档、图片与文章

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: A lightweight CRM/ERP platform designed for engineering and manufacturing teams.
> L145: |**AI Assistant**|Multi-provider AI chat with CHAT/COMMANDS modes, browser agent, web search, file management|
> L159: Ollama (local), Anthropic, OpenAI, Google, Mistral, Groq, DeepSeek, OpenRouter, OpenCode — configurable via Settin

## 星数曲线

```mermaid
xychart-beta
    title "OlegUshakov-pl/CRM 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ddb318254014` · [字段定义](../../DATASET.md)*
