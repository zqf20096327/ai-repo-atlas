# necoz-oss/changelog-bot

⭐ 69 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/necoz-oss/changelog-bot) · [官网](https://changelog-bot-docs.vercel.app) · 组织维护

**给开发者从 Git 历史与 PR 自动生成 changelog 的 CLI/GitHub Action**

@nyaomaru/changelog-bot 将 Git 历史、PR 标题与 GitHub release notes 组装为可读的 changelog 条目，含 compare 链接与重复版本检查。提供 CLI、composite GitHub Action 与 reusable workflow 三种运行形态；输出目的地可为本地预览、写文件或开 PR（需 GitHub 认证与 write 权限）。默认排除自动化 changelog/version-bump PR，可用 flag 保留。AI 生成（OpenAI/Anthropic/Gemini/xAI）为可选，无 key 时走确定性生成；WHY 注释为实验性、尽力而为。要求 Node.js ^22/^24/^26。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Git 历史、PR 标题与 release notes 生成 changelog，含 compare 链接与重复版本检查
- CLI / composite Action / reusable workflow 三种运行形态
- 默认排除自动化 changelog 与 version-bump PR，可按匹配策略保留
- 可选 OpenAI/Anthropic/Gemini/xAI 生成；无 AI key 时确定性生成仍可用

## 适用场景

- 发布新版本时自动生成 CHANGELOG.md 条目并以 PR 形式提交
- 本地预览拟发布的 changelog 后再决定写入
- 在 CI 中以 reusable workflow 为多仓库统一生成发布说明

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: `@nyaomaru/changelog-bot` turns Git history, pull requests, and release notes into a readable changelog entry. Previ
> L28: - Supports `all` and `user` audiences, configurable output destinations, and optional OpenAI, Anthropic, Gemini, or

## 星数曲线

```mermaid
xychart-beta
    title "necoz-oss/changelog-bot 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 41 --> 68
    line [43, 44, 45, 46, 47, 49, 50, 51, 52, 53, 54, 55, 56, 57, 66, 66]
```

2026-12-04 43 → 2027-01-02 66（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1d3f9036b71c` · [字段定义](../../DATASET.md)*
