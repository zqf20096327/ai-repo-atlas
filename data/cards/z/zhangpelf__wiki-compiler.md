# zhangpelf/wiki-compiler

⭐ 47 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/zhangpelf/wiki-compiler) · [官网](https://skillhub.cn/skills/user_7e6ec712/wiki-compiler) · 个人维护 · 中文 README

**个人知识库编译 Skill：三层架构沉淀笔记并自动生成索引**

以 Claude Code Skill 形式分发的知识管理系统：将原始资料按 Raw→Refined→Summary 三层组织，/wiki-compiler 编译后自动生成带标签的 summary 索引，哈希账本实现增量编译防重；/wiki-dream 对 stub、陈旧、枢纽节点做结构感知采样补全；/wiki-weaver 做句级溯源的学术综述。V3.1 附带零 LLM 调用的 Python 脚本做知识图谱持久化与矛盾初筛（成熟度错配/否定词/数字分歧/Jaccard 四信号）。安装方式为 git clone 并配置 RAW_DIR/WIKI_DIR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层卷积知识架构（Raw/Refined/Summary）逐层压缩、按需下钻
- 增量编译：哈希防重 + compiled_ledger.json 账本 + 自动补齐缺失索引
- 知识图谱 JSON 持久化脚本，输出孤儿/枢纽/幽灵引用/stub 统计
- 矛盾检测引擎零 LLM 调用初筛，输出可直接交给 LLM 的 pairwise prompt

## 适用场景

- 把论文、资料扔进 raw/ 自动编译成带索引的 Obsidian 风格知识库
- 定期检测笔记库中互相矛盾的结论并让 LLM 复核
- 用双链图谱查看知识库的孤岛页面与待补概念

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L1: SkillHub TRACE — **👉 在 SkillHub 一键安装本 Skill**
> L121:     B -->|增量检测| C[🤖 Layer 1 → Layer 2]

## 星数曲线

```mermaid
xychart-beta
    title "zhangpelf/wiki-compiler 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-12-03 46 → 2027-01-01 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1b1d8780d198` · [字段定义](../../DATASET.md)*
