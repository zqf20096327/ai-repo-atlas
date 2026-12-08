# astmirzhan/Grand-Mobile-Decentrathon-6.0

⭐ 4 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/astmirzhan/Grand-Mobile-Decentrathon-6.0) · 组织维护

**面向 Flutter ARB 文件的本地化 QA 工具：代码检查加 LLM 分析**

locqa 对 Flutter ARB 翻译文件做质量检查：与源文件逐键对比，执行 11 类检查（占位符、复数结构、文字系统、术语表、哈萨克语后缀和谐等），每键输出一条发现及建议修复，并生成供母语者逐条复核的静态审校页面与带 SHA-256 清单的修复版 ARB。代码检查离线可用，LLM 仅用于代码无法判定的场景（长度溢出、直译、语义错误），报告声明哪些项经 LLM 检查。附 Dart 端 kk_affix 集成包与 Uzbek 结构检查脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 类检查：占位符、ICU 复数、文字系统、术语一致性、哈萨克语后缀和谐等
- LLM 仅用于代码无法判定的项，报告声明已检与未检范围
- 离线代码检查模式（--no-llm），无需 API key
- 母语者复核页面与 finalize 流水线，仅发布通过校验的修复文件

## 适用场景

- 发布俄语/哈萨克语双语 Flutter 应用前批量检查 ARB 翻译
- 让母语者在生成的审校页面上确认 AI 修复建议
- 复现哈萨克语后缀和谐、俄哈字母混用等语言专属检查

## 场景标签

 · 领域:开发者工具/本地化质量检查

## 证据(README 行号)

> L29: |**Works without keys**|Yes. Code checks run offline with `--no-llm`. The LLM adds meaning checks|
> L32: stand out. The LLM is used only where code cannot decide (calques, length overflow, wrong meaning).

## 星数曲线

```mermaid
xychart-beta
    title "astmirzhan/Grand-Mobile-Decentrathon-6.0 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-29 3 → 2026-12-08 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f47f11167b1c` · [字段定义](../../DATASET.md)*
