# mozilla/ai-dev

⭐ 583 · Python · MPL-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/mozilla/ai-dev) · 组织维护

**Mozilla 用机器学习辅助缺陷与质量管理的分类器工具集**

面向软件工程任务的机器学习项目：从 Bugzilla 与 mozilla-central（Firefox）仓库挖掘数据，训练并提供约 18 个分类器，覆盖缺陷判定、回归检测、测试选择、指派建议、垃圾邮件识别等任务。提供训练脚本与分类脚本，未自行训练时会自动下载已训练模型；训练可经由 PR 描述触发 Mozilla 的 Taskcluster CI 执行。数据与训练好的模型可独立于本工具使用。需 Python 3.14+ 与 uv 管理依赖，libgit2 可能需要安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 18 个软件工程分类器：缺陷判定、回归检测、测试选择、指派建议等
- 未训练时运行分类器会自动下载已训练模型
- 通过 PR 描述中的关键字在 Taskcluster CI 上触发模型训练
- 训练数据与生成的模型可独立于工具本身使用

## 适用场景

- 对 Bugzilla 缺陷自动分类缺陷类型与是否为回归
- 为补丁选择需要运行的测试
- 检测可能引发测试失败或被回退的补丁
- 基于其生成的数据独立训练自己的模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: Bugbug aims at leveraging machine learning techniques to help with bug and quality management, and other software en
> L52: - **testselect** - The aim of this classifier is to select relevant tests to run for a given patch.
> L90: To use a model to classify a given bug, you can run `python -m scripts.bug_classifier MODEL_NAME --bug-id ID_OF_A_B

## 星数曲线

```mermaid
xychart-beta
    title "mozilla/ai-dev 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-05"]
    y-axis "stars" 581 --> 584
    line [582, 583]
```

2026-11-29 582 → 2026-12-05 583（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `bb80defb8998` · [字段定义](../../DATASET.md)*
