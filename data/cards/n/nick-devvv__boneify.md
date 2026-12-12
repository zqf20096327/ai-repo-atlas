# nick-devvv/boneify

⭐ 3 · TypeScript · 推送 2026-11-15 · [GitHub](https://github.com/nick-devvv/boneify) · [官网](https://boneify.vercel.app) · 个人维护

**逐句核对 AI 输出与原文档并在 PDF 上标证的可运行工具**

Boneify 接收一份原始文档与 AI 生成的总结文本，逐句判定为 Correct/Wrong/Made up，并给出出处凭证（页码、条款、引文），在 PDF 中框出对应位置。内部由读取模块 NDI、判定模块 Drex（置信度低于 60% 转人工复核）、Adobe PDF Embed API 证据展示和改写模块 Intern 组成。无 API key 时离线运行，使用内置读取器与简单规则。为 Next.js 应用，本地通过 git clone 与 npm 运行。README 中的性能对比数据由项目自身 API 提供，未经独立验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐句核验并输出 Correct/Wrong/Made up 三类判定与出处凭证
- Adobe PDF Embed API 在原文 PDF 中框选对应条款
- 置信度低于 60% 的句子标记为待人工复核
- 无 key 时离线运行（内置读取器与简单规则）

## 适用场景

- 核对 AI 生成的合同摘要是否与原文一致
- 检查 RAG 回答中哪些句子有原文依据
- 标记需人工复核的低置信度句子

## 场景标签

 · 领域:文本核验/事实核查工具

## 证据(README 行号)

> L5: **Fossil or fiction?** Boneify checks every sentence an AI writes against the original document, and shows you the p
> L15: Add the original document, paste what an AI wrote about it and press **Check**. Every sentence comes back **Correct

## 星数曲线

```mermaid
xychart-beta
    title "nick-devvv/boneify 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1109d34fa5cd` · [字段定义](../../DATASET.md)*
