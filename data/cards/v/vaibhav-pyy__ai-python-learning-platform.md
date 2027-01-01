# vaibhav-pyy/ai-python-learning-platform

⭐ 10 · Python · 推送 2026-10-01 · [GitHub](https://github.com/vaibhav-pyy/ai-python-learning-platform) · 个人维护

**给学习者提供渐进式提示式 AI 导师的 Python 练习桌面应用**

基于 PyQt5 与 SQLite 的教学练习桌面应用：学习者在内置代码编辑器中完成教师布置的题目，按五级提示阶梯逐步获取 AI 提示（每题限 5 次，从概念方向到部分骨架代码），并提交代码获取 AI 评估反馈。应用通过 Hugging Face Inference Providers 调用 Qwen2.5-Coder-7B-Instruct，本身不训练模型；附带基于按键次数与代码字符比的诚信指标供教师复核。限制包括不执行代码、无测试用例、单机单数据库、无许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级渐进式提示阶梯，每题限用 5 次
- AI 代码评估（只读代码，不执行、不跑测试用例）
- 按键/字符比诚信指标提示教师复核
- 角色登录（教师/学习者）、PBKDF2 密码哈希、SQLite 存储

## 适用场景

- 编程课程中学生练习 Python 时逐步获取提示而非直接答案
- 教师布置题目并复核学生提交与 AI 反馈
- AI 辅助编程教育的教学研究原型

## 场景标签

 · 领域:教育/AI 辅助编程学习

## 证据(README 行号)

> L3: A desktop application for practising Python with an AI tutor. Learners solve instructor-set problems
> L62: |LLM|`Qwen/Qwen2.5-Coder-7B-Instruct` through Hugging Face Inference Providers (`huggingface_hub.InferenceClient`)|
> L85: ## How the AI is used

## 星数曲线

```mermaid
xychart-beta
    title "vaibhav-pyy/ai-python-learning-platform 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `673665174450` · [字段定义](../../DATASET.md)*
