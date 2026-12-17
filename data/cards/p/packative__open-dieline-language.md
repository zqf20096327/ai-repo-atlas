# packative/open-dieline-language

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/packative/open-dieline-language) · [官网](https://packative.github.io/open-dieline-language/) · 个人维护

**用文本描述包装刀线的 DSL，供人/程序/AI 写刀线并导出 DXF**

ODL 将包装（折叠纸盒等）刀线定义为文本程序：命名面板、折痕与切割，带参数、材质值、折叠步骤与可校验的接合规则，问题带错误码。仓库提供 LALR(1) 语法、解析后刀线的 JSON Schema、Python 参考处理器（校验、求值、导出 DXF）与左侧代码右侧预览的编辑器 ODL Studio。语言明确面向 AI 模型书写：语法可驱动受限解码，站点发布 llms.txt 与每页 Markdown 副本。范围排除排料、3D 渲染与印刷加工区域，由 CAD 系统处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文本形式的刀线语言：参数化尺寸、命名面板、折叠步骤与可验证接合
- LALR(1) 语法与 JSON Schema 两个机器可读定义
- 参考处理器支持校验、求值并导出 DXF 与 JSON
- AI agent 支持页：spec-card、AGENTS.md、llms.txt 发布

## 适用场景

- 用参数化文本代替手工 CAD 绘制折叠纸盒刀线
- 让 AI 模型按语法生成并校验刀线程序
- 通过文本 diff 审阅刀线设计的改动
- 导出 DXF 供 CAD 系统继续处理

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L27: says those things, in a text file that a person, a program or an AI model can read,
> L131: ## For AI agents
> L133: ODL is designed to be written by language models.

## 星数曲线

```mermaid
xychart-beta
    title "packative/open-dieline-language 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-16 7 → 2026-12-17 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `fc8da2d133b2` · [字段定义](../../DATASET.md)*
