# crimeacs/fastscan

⭐ 8 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/crimeacs/fastscan) · 个人维护

**秒级近重复检测 CLI：代码克隆、JSONL 去重、大规模相似对**

零依赖 Rust 工具，提供三种能力：jscpd/SARIF 兼容的近重复代码克隆检测（28 种文件类型）、JSONL 文本模糊去重（三元组相似度、阈值可调）、SIMD 加速的全对全相似比对（minhash/LSH 类指纹，Tanimoto）。安装方式含 shell 脚本、cargo、pip、npx，可在 GitHub Actions 中输出 code scanning 结果，并提供 hook 接入 Claude Code/Cursor 等编码 agent 检查重复编辑。纯指纹比对，无模型调用；不含与文本语义改写的检测（README 自述）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- jscpd 兼容克隆检测，支持 SARIF/json 报告与 GitHub Actions 集成
- JSONL 百万级去重，逐对验证后删除，不可读记录保留并计数
- SIMD（NEON/AVX2）全对全比对，PubMed 421 万亿对 274 秒（自述基准）
- fastscan hook 检查编码 agent 的每次编辑并指出已有代码位置

## 适用场景

- 清洗 LLM 训练集中的近重复 JSONL 文本
- CI 中检测仓库重复代码块并生成 code scanning 报告
- 化学分子 FPS 指纹相似对筛选
- 给 Claude Code 加 hook 防止 agent 重复造轮子

## 场景标签

 · 领域:开发工具/数据质量

## 证据(README 行号)

> L17: **Finds everything that occurs twice.** Give it a codebase, a dataset, a list of molecules or a day of ground
> L113: **Coding agents** like to write again what exists already. `fastscan hook` checks each edit, and tells the agent
> L129: Takes JSON Lines, or plain text with one text per line. The similarity is the share of common groups of three word

## 星数曲线

```mermaid
xychart-beta
    title "crimeacs/fastscan 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 7, 7]
```

2026-12-24 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5ac6b292c343` · [字段定义](../../DATASET.md)*
