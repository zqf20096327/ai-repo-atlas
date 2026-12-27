# CatCatUncle/AijentraWork

⭐ 474 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/CatCatUncle/AijentraWork) · [官网](https://aijentra.com/ai-office/) · 个人维护 · 中文 README

**本地 AI 办公智能体：一句话生成可编辑的 PPT/Word/Excel**

桌面端/CLI/服务端一体的本地 AI 办公智能体：用户输入一句任务，应用自行规划、调用工具并验收，交付 PPTX/DOCX/XLSX/HTML 等真实文件而非聊天回复。通过「设置→模型」接入云 API（OpenAI/Anthropic/DeepSeek/通义/智谱/Kimi/火山方舟/OpenRouter/Ollama 预设），或直接把本机已装的 Claude Code/Codex 当执行引擎；技能以 Markdown 文件放入 skills/ 目录即生效。支持多任务并行、定时任务、IM 通知、无限画布创作、多人私有化部署。PolyForm Noncommercial 许可，个人非商用免费，企业商用需购买授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交付可编辑的 PPT/Word/Excel/网页文件，支持在成果面板核对磁盘文件
- 技能以 skills/<名字>/skill.md 存放即生效，不改代码不重启
- 模型可在多个云服务商预设间切换，也可用本机 Claude Code/Codex 作为引擎
- 支持 Docker 自动 HTTPS 部署，多租户、席位、额度与权限管理

## 适用场景

- 用一句任务把 Excel 数据做成复盘 PPT 并局部修改
- 定时抓取新闻生成晨报并推送到飞书
- 图片/视频/短剧创作的无限画布工作流
- 企业私有化部署给团队多人使用办公智能体

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: 读项目资料、整理表格、写周报，交付能继续编辑的 PPT、Word 和 Excel。
> L106:  一句话进去，Aijentra Work 自己规划、动手、验收，出来的是 PPTX / DOCX / XLSX / HTML 文件
> L119: DeepSeek / 通义 / 智谱 / Kimi / OpenRouter / Ollama 界面点一下就切；本机装了 Claude Code / Codex 的，一键拿它当发动机，不用另买 token。配置与成果文件留在本机

## 星数曲线

```mermaid
xychart-beta
    title "CatCatUncle/AijentraWork 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 461 --> 475
    line [464, 462, 464, 467, 468, 469, 470, 472, 470, 472, 473, 474]
```

2026-12-10 464 → 2026-12-27 474（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6439fce2b963` · [字段定义](../../DATASET.md)*
