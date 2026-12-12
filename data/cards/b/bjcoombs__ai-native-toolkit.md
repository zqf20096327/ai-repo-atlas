# bjcoombs/ai-native-toolkit

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/bjcoombs/ai-native-toolkit) · 个人维护

**为 AI 参与开发的仓库提供就绪度评估与技能集的 Claude Code 插件**

以 Claude Code 插件形式提供一组 agent skills：/assess 用确定性引擎给仓库的 AI agent 就绪度评分并输出 1-4 级自主度 Step 与阻塞门；/huddle 做六顶思考帽多方 deliberation；/deslop 检测并清除 AI 生成文本痕迹；/skill-forge 经评审轮次加固技能；另有跨仓库同步、状态报告与文档矛盾检测等技能。部分技能提供独立 ZIP，可上传至支持 skills 格式的任意助手。还提供同名 GitHub Action 作为 CI 门禁，采集数据阶段零 AI token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /assess 输出自主度 Step（1 Assisted 到 4 Autonomous）及阻断下一级的具名门
- 生成复杂度热点热图与文档可导航性图 SVG，支持前后对比与三类公共仓库校准
- /deslop 基于 Wikipedia 的 AI 写作特征清单检测夸饰、三段式、填充措辞等
- CI 门禁（GitHub Action）与 /assess 共用确定性引擎，采集阶段零 AI token

## 适用场景

- 评估仓库是否已具备让 AI agent 安全自主贡献的条件
- 在 PR 流程中以 CI 门禁持续约束代码库的 AI 可读性
- 批量同步并巡检组织下多个仓库的状态与就绪度
- 清洗 AI 生成文档中可辨识的写作痕迹

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: This is a Claude Code plugin with skills and agents for AI-native development. It is also a set of standalone skills
> L17: > **Here from the GitHub Marketplace?** You found the **AI-Readiness Assess Gate**, the CI-gate half of this toolki
> L29: - **`/assess`** measures how ready a codebase is for AI agent contributors (the glossary explains each term in plai

## 星数曲线

```mermaid
xychart-beta
    title "bjcoombs/ai-native-toolkit 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-12"]
    y-axis "stars" 31 --> 38
    line [32, 33, 34, 35, 36, 37, 36, 36]
```

2026-11-13 32 → 2026-12-12 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `45ae975f8cdb` · [字段定义](../../DATASET.md)*
