# milock/humanizer

⭐ 10 · Python · MIT · 推送 2026-09-15 · [GitHub](https://github.com/milock/humanizer) · 个人维护

**为 Claude Code 等 LLM agent 提供去除文稿中 AI 痕迹的写作技能**

以 Markdown 技能文件形式交付的可移植写作技能，可安装进 Claude Code、粘贴到 Cursor 等宿主，或作为系统提示词接入任意 LLM API。工作流分六级严重度扫描 16 种结构性 AI 痕迹与三层词汇问题，在不抹平作者声音的前提下重写问题片段；支持可选的声音画像校准、渠道感知严格度与引导式设置。自身不发起 API 调用，定位为发送前的最后编辑环节，且声明不是检测器规避工具。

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

- 六级严重度体系覆盖编造统计、结构化 AI 痕迹、风格拖累与观察项
- 16 种结构模式与三层词汇目录、标点预算、禁用开头
- 可选的八问引导设置生成个人/品牌声音画像
- 输出标注所改内容并自审二遍，附带 CI 校验脚本

## 适用场景

- 发布前清理 AI 辅助撰写的邮件、博客或社媒帖中的 AI 痕迹
- 为品牌维护统一声音画像并保持多渠道文案一致
- 在 CI 或其他写作 agent 流程中串联做最后一道审校

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: Humanizer is a portable writing skill — a Markdown entrypoint with supporting references you can install into Claud
> L89: |`references/patterns.md`|Full AI-tell catalog (16 structural patterns, 3-tier vocab, punctuation budgets, banned o
> L61: Load the entrypoint and the references into your API integration's system instructions, or provide tools that can r

## 星数曲线

```mermaid
xychart-beta
    title "milock/humanizer 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-10-29", "2026-11-06", "2026-11-08", "2026-12-21"]
    y-axis "stars" 9 --> 12
    line [11, 10, 11, 10, 10]
```

2026-10-18 11 → 2026-12-21 10（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1358a559fed7` · [字段定义](../../DATASET.md)*
