# andykear/FileMaker-XMLsnippet-Layout-Claude-Skill

⭐ 15 · CC-BY-4.0 · 推送 2026-11-18 · [GitHub](https://github.com/andykear/FileMaker-XMLsnippet-Layout-Claude-Skill) · [官网](https://clockworkct.co.uk) · 个人维护

**让 Claude 生成可粘贴 FileMaker 布局 XML 的逆向规格技能**

由 Andrew Kear（Clockwork Creative Technology）以 CC BY 4.0 开源的 Claude 技能包，内含 SKILL.md 与约 1800 行规格文档。规格通过对剪贴板往返测试（生成→粘贴→另存→导出→diff）逆向得出，覆盖全部 18 种布局对象类型、主题/CSS 序列化模型、锚定规则与标志位，并记录了 FileMaker 静默丢弃元素的失败模式。安装方式为下载 Release zip 并上传至 Claude 组织的技能库；要求 Claude Pro/Team/Enterprise 且启用 Skills 支持。作者声明方法为模型无关设计，但仅对 Claude 做过测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖全部 18 种布局对象类型的 fmxmlsnippet 规格文档（约 1800 行）
- 全部结论经生成→粘贴→导出→diff 的往返测试验证
- 记录多对象 Text/Button 粘贴拼接损坏 bug 的根因与修复方案
- 整版重主题化（retheming）功能标注为未完成，不建议用于生产布局

## 适用场景

- 让 Claude 生成可直接粘贴进 FileMaker 布局模式的对象 XML
- 检查现有 fmxmlsnippet 是否含粘贴处理错误
- 结合 DDR 或 Save as XML 导出，用真实字段与关系名生成布局

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: A Claude skill that gives AI models a deterministic, empirically verified foundation for generating and analysing Fi
> L48: Covers all 18 layout object types, the full theming/CSS serialization model, object anchoring, and a multi-object T
> L67: **Generate layout objects:**

## 星数曲线

```mermaid
xychart-beta
    title "andykear/FileMaker-XMLsnippet-Layout-Claude-Skill 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [16, 15, 15]
```

2026-12-03 16 → 2027-01-01 15（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5c4bafe12954` · [字段定义](../../DATASET.md)*
