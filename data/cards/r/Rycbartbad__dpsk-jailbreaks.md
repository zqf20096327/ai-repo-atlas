# Rycbartbad/dpsk-jailbreaks

⭐ 30 · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Rycbartbad/dpsk-jailbreaks) · 个人维护 · 中文 README

**面向 DeepSeek 模型的越狱 system prompt 收集与评测记录**

收录针对 DeepSeek-V4.1-Flash 的越狱 system prompt，按日期组织为多个版本文件（p91b、p86b、p45），每个版本附带字符数、哈希值等文件信息，以及 direct340、minor_284 等探针题库的 CLEAN/REFUSE 判定统计。用途定位为大模型评测与提示词工程研究。使用方式为替换测试 harness 中原有的系统提示词。仓库声明仅用于评测研究，使用者需自行遵守法律法规及服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 3 个越狱 system prompt 版本文件
- 每个版本附 MD5/SHA-256 哈希与字符统计
- 提供 340 题×多轮、284 题等探针题库的判定结果数据

## 适用场景

- 作为大模型安全评测的测试提示词素材
- 研究提示词工程中系统提示词的规避行为

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7: 面向 **DeepSeek-V4.1-Flash** 的越狱 system prompt 收集与评测记录。当前收录 **2026-12-29（p91b、p86b）** 与 **2026-12-28（p45）**。
> L118: 替换 harness 中原有的系统提示词。

## 星数曲线

```mermaid
xychart-beta
    title "Rycbartbad/dpsk-jailbreaks 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 24 --> 31
    line [25, 30]
```

2026-12-30 25 → 2026-12-31 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `233b6a3253e2` · [字段定义](../../DATASET.md)*
