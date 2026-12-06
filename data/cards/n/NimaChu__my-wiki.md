# NimaChu/my-wiki

⭐ 131 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/NimaChu/my-wiki) · [官网](https://www.npmjs.com/package/my-wiki-skill) · 个人维护 · 中文 README

**AI Agent 维护的本地优先知识库，问答结论可溯源到原文**

将网页、PDF、图片和办公文档整理成 Markdown 概念的知识库应用：先保存证据原件并提取正文为 Reference，再由 Agent 从多篇 Reference 蒸馏出可复用的 Concept 并链接回出处；通过知识图谱浏览概念，或用 Viki 在所选星系内问答并查看引用。知识库文件独立于应用仓库，无需云数据库或向量库，支持 .mywiki 格式分享与 OKF 导出。可用 Codex、Claude Code、OpenCode 直接操作，或以 Skill 形式安装到其他工作区。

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

- 证据链机制：Concept 蒸馏后链接回 Markdown Reference 原文
- 可用 Codex、Claude Code 或 OpenCode 直接打开仓库操作同一知识库
- .mywiki 分享整个知识星系及关联证据，导入前可预览冲突
- 知识库为纯 Markdown 文件，可用 RAG 检索

## 适用场景

- 把零散的网页、PDF、文档整理成带出处的个人知识库
- 让 Agent 按库内资料回答问题并附上证据链接
- 把整理好的知识星系分享给他人或导出 OKF 目录

## 场景标签

`AI 助手` `知识库管理` `知识图谱` · 领域:对话与助手

## 证据(README 行号)

> L5: **My Wiki 是一个由 AI Agent 维护的本地优先知识库。** 它把网页、PDF、图片和办公文档整理成可复用的 Markdown 概念，让重要结论能追溯到原文。
> L32: 3. **检索与复用。** 在知识图谱中浏览概念，或用 Viki 在所选星系内问答、查看引用，按需联网补充。Viki 可使用本地 CLI 或配置的模型 API；网页修复和蒸馏使用本地 Agent CLI。

## 星数曲线

```mermaid
xychart-beta
    title "NimaChu/my-wiki 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-06"]
    y-axis "stars" 123 --> 132
    line [124, 127, 128, 129, 130, 131, 131]
```

2026-11-06 124 → 2026-12-06 131（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4c2330c804de` · [字段定义](../../DATASET.md)*
