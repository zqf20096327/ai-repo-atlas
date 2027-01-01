# Undertone0809/gcop

⭐ 197 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Undertone0809/gcop) · [官网](https://gcop.zeeland.studio) · 个人维护

**给 Git 用户的 AI 提交信息生成与工作流命令工具**

以 Python 包形式安装的 Git 命令行助手，为开发者自动生成提交信息：分析暂存区改动后给出候选 commit message 供选择，并从仓库历史提交中学习团队写作风格。提供 20 多个 Git 快捷命令（git c/git ac/git undo/git p/git pf 等）与别名，通过 config.yaml 配置语言模型的 model_name 与 api_key，支持自定义提交模板与提示词。要求 Python 3.8+、Git 与 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分析改动并生成多个候选提交信息，方向键选择后提交
- 从仓库提交历史学习，适配团队 commit 风格
- 20+ Git 快捷命令与别名（git ac/undo/p/pf/gconfig）
- 自定义提交模板与提示词，项目级配置

## 适用场景

- 不想手写 commit message 时让 AI 生成候选
- 统一团队提交信息的格式与风格
- 用快捷命令简化 add/commit/push 流程

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: GCOP (Git Copilot) - Your AI-powered Git assistant that transforms messy commits into meaningful stories. It automa
> L17:  - Let AI analyze your changes and generate contextually perfect commit messages
> L77:    model:

## 星数曲线

```mermaid
xychart-beta
    title "Undertone0809/gcop 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 196 --> 198
    line [197, 197]
```

2026-12-03 197 → 2027-01-01 197（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6b6e857fc846` · [字段定义](../../DATASET.md)*
