# DevVettel/turkish-humanizer

⭐ 34 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/DevVettel/turkish-humanizer) · 个人维护

**面向土耳其语使用者的 AI 文本去机器痕迹改写 Skill**

以 SKILL.md 形式分发的提示词技能，用于检测并重写土耳其语文本中的 AI 写作痕迹。内置 47 条模式与 6 条过度纠正模式目录，按强度标签决定单次或组合触发；改写时保持含义、数字、术语与专有名词不变，也支持仅输出检测结果不改动原文。配套 tara.py 命令行扫描工具，仅用 Python 标准库统计句长分布与后缀拼写。提供面向 Claude、Claude Code、ChatGPT、Gemini、Codex 等多种接入方式。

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

- 47 条 AI 写作模式与 6 条过度纠正模式目录，带强度标签
- 仅检测模式：不重写、输出带模式代码的检查报告
- 保留数字、日期、术语、专有名词，不改写代码块与链接
- tara.py 扫描器仅依赖 Python 标准库，无需安装

## 适用场景

- 把 AI 生成的土耳其语文本改写得更自然
- 发布前检查文章是否残留机器写作痕迹
- 让模型输出保持正式语体或贴近个人文风

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L34: turkish-humanizer bu örüntüleri yakalar ve metni yeniden yazar. İsterseniz yeniden yazmadan yalnızca hangi örüntüle
> L42: Katalogda 47 örüntü ve 6 aşırı düzeltme örüntüsü var. Her örüntünün bir güç etiketi var: Güçlü olanlar tek görülüşt
> L50: |**Claude** (claude.ai, masaüstü, mobil)|Skill olarak yükleyin|2 dakika|

## 星数曲线

```mermaid
xychart-beta
    title "DevVettel/turkish-humanizer 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 23 --> 35
    line [24, 25, 26, 29, 30, 31, 34, 34]
```

2026-12-04 24 → 2027-01-02 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `884d5a7f2147` · [字段定义](../../DATASET.md)*
