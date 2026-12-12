# BrunoMiguens/translating-products-skill

⭐ 12 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/BrunoMiguens/translating-products-skill) · 个人维护

**为 agent 提供产品内容本地化翻译与质检的技能套件**

一组遵循开放 SKILL.md 格式的 Agent Skills，用于产品内容的本地化翻译与翻译质检。安装后由 `translating-products` 编排器按请求选择语言、文字系统、产品面、平台与审校技能；工作流为 inspect→translate→refine→integrate→review。技能覆盖 Web、移动、Flutter、应用商店、营销、文档等场景及阿拉伯语、日语、中文等 10 余种语言专项。依赖支持 SKILL.md 的宿主（Claude Code/Codex/Cursor 等）运行，README 声明产出为 AI 生成、未经人工译者审校。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编排器按请求自动选择所需的语言/平台/产品面/审校技能
- 覆盖 10 余种语言专项技能与 iOS/Android/Flutter 平台适配
- 项目证据优先：术语表、翻译记忆、受保护值；任务中不下载未知技能
- 以 npx skills add 一条命令安装到多个 agent 宿主

## 适用场景

- 把 iOS 引导流程翻译成日语和阿拉伯语等多语言版本
- 审校项目中的翻译并保留占位符与既有术语
- 为商店列表、营销文案、技术文档做本地化

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Human Translation Skills is a portable suite of Agent Skills for translating
> L9: review skills needed for the request. It works with Claude Code, Codex, Cursor,
> L94: inspect → translate → refine → integrate → review

## 星数曲线

```mermaid
xychart-beta
    title "BrunoMiguens/translating-products-skill 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-04 10 → 2026-12-12 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `20ed07c0a70f` · [字段定义](../../DATASET.md)*
