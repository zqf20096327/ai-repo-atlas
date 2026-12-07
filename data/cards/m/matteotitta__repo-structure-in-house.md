# matteotitta/repo-structure-in-house

⭐ 74 · MIT · 推送 2026-12-03 · [GitHub](https://github.com/matteotitta/repo-structure-in-house) · [官网](https://genesysgrowth.com) · 个人维护

**给企业内部营销者的 Claude Code 上下文目录模板**

一个仓库模板（Use this template 复制使用）：为内部营销团队提供文件夹结构，把 ICP、竞品、定位、信息、品牌语调等公司上下文写入 context/，使 Claude Code 每次生成营销稿件前先读取这些文件，避免每次会话重复解释产品。仓库自带一个虚构 B2B SaaS 公司的填写示例（example/pulse-analytics/），每个文件夹含一页 CLAUDE.md 说明用途。填写类 skills 与 outputs 流水线 skills 不在本仓库内，需另行随课程获取。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- context/ 目录承载公司背景，Claude Code 写作前先读取
- 含虚构 B2B SaaS 公司的完整填写示例
- 每个文件夹附一页 CLAUDE.md 说明填写内容
- 通过 GitHub 模板一键复制（gh repo create --template）

## 适用场景

- 营销团队让 Claude Code 生成符合公司语气的落地页与发布计划
- 集中维护 ICP、竞品与定位信息供 AI 写作引用
- 为多个营销产出（landing page、LinkedIn 帖）保持一致的上下文来源

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: The folder layout that gives Claude Code your company's context before it writes anything. Fork it, fill `context/` 
> L17: 2. **Read the example first.** `example/pulse-analytics/` is a made-up B2B SaaS company with every context file fil

## 星数曲线

```mermaid
xychart-beta
    title "matteotitta/repo-structure-in-house 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-21", "2026-11-25", "2026-12-07"]
    y-axis "stars" 67 --> 75
    line [68, 70, 71, 72, 73, 74, 74]
```

2026-11-07 68 → 2026-12-07 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `bbdb0859fc21` · [字段定义](../../DATASET.md)*
