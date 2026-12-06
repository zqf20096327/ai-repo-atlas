# Irsyadmr354/Lyceum

⭐ 114 · 推送 2026-12-05 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**给任意 LLM 用的 32 行通用系统提示词文件**

由 Royan 构建的 32 行、模型无关的系统提示词文件 Lyceum.md，为语言模型设定统一身份（Lumen）、工作区范围、八类任务类别与输出风格，按 9 阶段依赖顺序组织段落。无 API 封装、无插件、无需微调，直接粘贴到系统提示词槽位或以 AGENTS.md/CLAUDE.md/GEMINI.md 命名放入 agent harness。附带 15 个模型上的单次验证记录（12/15 完成、0 次策略拒绝），并说明硬化宿主环境中的已知上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 行模型无关系统提示词，粘贴即用于任意模型
- 9 阶段依赖式段落结构（身份/推理/工作区/请求处理/输出规则等）
- AGENTS.md/CLAUDE.md/GEMINI.md 命名支持 agent harness 自动读取
- 15 模型单次验证记录归档于 Proof Page

## 适用场景

- 给任意聊天模型设定统一的会话框架与输出风格
- 为 agent harness 提供项目级系统指令文件
- 参考其段落组织方式构建自己的系统提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Lyceum** is a 32-line, model-agnostic system prompt built by **Royan**. It gives any language model one clear fra
> L26: No API wrapper. No plugin. No fine-tune. Paste `Lyceum.md` into any system prompt slot or coding harness. The frame

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 112 --> 115
    line [113, 114, 114]
```

2026-12-04 113 → 2026-12-06 114（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1b7e118da316` · [字段定义](../../DATASET.md)*
