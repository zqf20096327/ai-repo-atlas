# SeanLuis/inkset

⭐ 3 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/SeanLuis/inkset) · [官网](https://seanluis.github.io/inkset/) · 个人维护

**给编程 Agent 用的 Logo/品牌识别设计技能包**

以 Markdown 技能形式为编码 Agent 提供品牌识别工作流程：从 brief、探索、网格、精修到 SVG 制作、系统定义与使用手册共 17 个技能，每步带可度量检查。配合 Python 3 编写的 SVG 检查器（可选 headless-Chrome 渲染）检测尺寸闭合、viewBox 失配等问题，并用批评协议过滤通用化输出。通过 Claude Code/Codex 插件市场或 git clone 安装，供任何读取 Markdown 技能的 Agent 使用。注意：源码可用但非开源（PolyForm Internal Use 1.0.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个覆盖完整品牌识别流程的技能，从 new 到 manual/check
- 统一常量模型驱动 SVG master 与图纸，含一色回退与间隙处理
- Python 3 SVG 检查器：闭合计数器、viewBox 失配、描边应轮廓等检测
- 引用 NASA 1975、IBM、TfL 等公开手册提炼的使用规则

## 适用场景

- 用 Claude Code 或 Codex 为新项目走完整个品牌识别流程
- 让 Agent 绘制 wordmark 或符号并生成 SVG master
- 交付前用 check 技能审计品牌文件包
- 生成他人可独立执行的品牌使用手册

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Agent skills for designing logos, building production SVG masters and writing identity manuals that someone else ca
> L8: Inkset works with any coding agent that reads Markdown skills: **Claude Code**, **Codex**, **Devin**, **Cursor**, **
> L12: - **17 skills**, from a full identity project (`new`) down to single tasks such as drawing a wordmark, spacing a lo

## 星数曲线

```mermaid
xychart-beta
    title "SeanLuis/inkset 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cd4c89deeae8` · [字段定义](../../DATASET.md)*
