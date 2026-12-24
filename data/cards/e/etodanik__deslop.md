# etodanik/deslop

⭐ 58 · HTML · MIT · 推送 2026-12-23 · [GitHub](https://github.com/etodanik/deslop) · 个人维护

**给 Claude 用的润色技能：去除 AI 腔调改写草稿**

一个 Claude skill，由 SKILL.md 工作流、Python 扫描脚本与语料数据组成，用于改写草稿以去除 LLM 生成文本的典型特征。规则来自对比人类与模型文本的语料库/心理语言学研究，并在三个公开语料上验证。流程为：选定文体与读者→扫描问题清单→由外向内逐层修改→复扫检查新增问题与丢失的事实→达标即停。核心工具仅需 Python 3；深度扫描等可选工具需 Python 3.12 venv 安装 spaCy/torch/transformers/sentence-transformers。安装方式为把目录复制进 Claude 的 skills 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改写前后双向扫描，核对新增 AI 特征与丢失的事实（数字/代码/链接/否定/限定词）
- 特征清单可基于语料数据重新生成，以跟随模型版本变化
- 支持 7 种文体（chat/email/docs/code/essay/academic/fiction/marketing）分别设定目标
- 核心扫描工具仅需 Python 3，附带 evals 验证脚本与 A/B 测试样本

## 适用场景

- 让 Claude 把 AI 味重的邮件或文档改写得更像人写的
- 扫描草稿逐句列出 LLM 文本特征
- 改写后核对有没有丢数字、链接等事实

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: deslop is a Claude skill that revises a draft to remove the fingerprints of LLM-generated prose. Its rules come from
> L27: Then ask Claude to "deslop this", "make this sound less like AI", or "run a slop pass" on a draft.

## 星数曲线

```mermaid
xychart-beta
    title "etodanik/deslop 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-23 58 → 2026-12-24 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `26665f5c35a0` · [字段定义](../../DATASET.md)*
