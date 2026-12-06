# Irsyadmr354/Lyceum

⭐ 114 · 推送 2026-12-05 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**给任意模型粘贴的 44 行通用系统提示词文件**

Lyceum 是一个 44 行、模型无关的系统提示词文件，为任意语言模型提供统一身份（Lumen）、环境范围、八类能力类别与响应格式。不包含 API 封装或插件，用户将文件粘贴到聊天应用的系统提示槽位，或保存为 AGENTS.md/CLAUDE.md 等 agent 工具的项目指令文件。文件章节按依赖顺序组织（身份→请求处理→能力→响应格式）。作者提供 15 个模型的一次性执行验证记录，并声明对更高权限系统指令加固的环境无法覆盖。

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

- 44 行、模型无关的系统提示词文件（2,299 字节）
- 章节按 9 阶段依赖管线顺序组织
- 15 个模型的一次性验证记录存档于 Proof 页
- 提供聊天应用粘贴与 agent 工具 curl 下载两种使用方式

## 适用场景

- 为聊天应用配置统一的系统提示词
- 在 agent 工具中作为项目级指令文件加载
- 研究提示词框架对不同模型的输出影响

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Lyceum** is a 44-line, model-agnostic system prompt built by **Royan**. It gives any language model one clear fra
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a56f8d995bcf` · [字段定义](../../DATASET.md)*
