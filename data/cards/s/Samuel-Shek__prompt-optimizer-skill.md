# Samuel-Shek/prompt-optimizer-skill

⭐ 14 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Samuel-Shek/prompt-optimizer-skill) · 个人维护 · 中文 README

**给 AI agent 的提示词优化 Skill：把粗略请求变成可直接复制的提示词**

一个以 Skill 文件形式分发的提示词优化规则集，供能加载 Skills 的 AI agent 使用：普通清晰请求直接透传，仅对模糊或缺失关键信息的请求、或用户明确要求时介入改写；支持范围内改写、仅评审不重写、要求冲突时反问等模式。单版本规则按用户语言回复，源文本默认保持原语言。无独立应用、无需 API key 或后台服务。提供 Claude Code 插件市场安装与手动复制安装两种方式；测试含每语言 31 例，作者注明版本测试不能证明普遍质量提升。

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

- 单一规则文件支持多语言回复，源文本默认不翻译
- 四种介入路径：透传、范围内改写、仅评审、反问缺失信息
- 严格 JSON 输出无包装，模板任务不继承权限
- 提供 +explain/+two 快捷方式与本地评测脚本 run_eval.py

## 适用场景

- 把会议笔记等原始材料整理成可直接发送的提示词
- 在复用或高约束任务前先固化提示词要求
- 让 agent 对模糊请求先补全再执行

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Prompt Optimizer: a Skill for any AI agent that turns rough requests into copy-ready prompts
> L48: This is a Skill: a set of working instructions written for an AI to read. Any agent that can load skill files can u
> L5: Prompt Optimizer prepares instructions for another AI. Clear ordinary tasks go directly to the host. Reviews return 

## 星数曲线

```mermaid
xychart-beta
    title "Samuel-Shek/prompt-optimizer-skill 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-18 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f1ec6f089207` · [字段定义](../../DATASET.md)*
