# 2332239652/novelai-assistant

⭐ 16 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/2332239652/novelai-assistant) · 个人维护 · 中文 README

**给 AI Agent 用的 NovelAI 提示词工程 Skill 资料库**

以 Agent Skill 形式组织的 NovelAI 提示词工程资料集：主入口 SKILL.md 定义标签语法、权重规则、模型参数与工作流，并按任务分流到 16 份专题资料，覆盖 V5 画风图鉴（501 款，含 style_string/uc/steps/cfg_scale/sampler 字段）、韩网 N5 语料反读、画师串登记册、Danbooru 中英标签对照表（5481 条）等。只生成提示词文本时无需账号或 MCP；已接入生图工具的 Agent 可按指定模型、参考图与预算调用生图服务，README 提供 MCP Server 的字段路由与计价核对说明。安装方式为克隆到 Agent 的 skills 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 501 款画风图鉴按 id 定位，读取 style_string、uc、steps、cfg_scale、sampler 字段
- 主入口按任务分流到 16 份专题资料（标签语法、权重规则、NSFW 体系、工作流）
- 含 118033 行 NAI3.1 画师 tag 列表与 5481 条中英标签对照
- 提供 novelai.me MCP 的 V5 精确参考字段路由与预算核对说明

## 适用场景

- 用中文描述画面，让 Agent 生成可复制的 Danbooru 风格提示词
- 查找特定画风的画师串、负面词与参数配方
- 给已接入生图工具的 Agent 配置参考图路由与预算检查

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L6: **一个面向 AI Agent 的 NovelAI 提示词工程 Skill —— 让 AI 用自然语言帮你写 Danbooru 风格提示词**
> L22: 主入口按任务分流到 16 份专题资料。原有标签词库、漫画、语料反读及旧模型资料保留。查阅历史接口记录时，以当前客户端实际支持的字段为准。
> L40: |`SKILL.md`|核心技能定义：标签语法、权重规则、模型参数、NSFW 体系、工作流|

## 星数曲线

```mermaid
xychart-beta
    title "2332239652/novelai-assistant 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-31 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `80a6a1f3c385` · [字段定义](../../DATASET.md)*
