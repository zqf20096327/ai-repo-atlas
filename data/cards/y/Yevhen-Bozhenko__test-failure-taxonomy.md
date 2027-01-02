# Yevhen-Bozhenko/test-failure-taxonomy

⭐ 12 · Java · MIT · 推送 2026-09-26 · [GitHub](https://github.com/Yevhen-Bozhenko/test-failure-taxonomy) · 个人维护

**测试失败归因分类法与判定规则，供测试分诊工程师复用**

将测试失败原因划分为五类（产品缺陷/测试代码缺陷/测试数据/环境配置/证据不足），并给出基于分诊工程师实际证据（错误信息、堆栈、日志、契约）的有序判定规则。作者用两个 LLM 对 21 个构造案例做有/无规则对照分类以检验规则，附提示词、评分器与标注案例集。运行需 Java 17 与 Maven；复现模型调用需自备 ANTHROPIC/OPENAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类失败归因分类与有序检查清单（TAXONOMY.md）
- 21 个标注案例、27 份证据文件，含完整与仅错误信息两种证据集
- 两模型有/无规则对照实验结果与逐条差异记录
- 提供 Maven 命令复算结果（免费，读取已存答案）

## 适用场景

- 测试分诊时按清单判断失败该归因产品、测试、数据还是环境
- 用 cases/ 案例集测试或训练人员的分诊能力
- 参考 prompts/ 设计失败归因的分类规则

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: This project is a taxonomy of test failure causes with rules for deciding between them, based on
> L18: |`TAXONOMY.md`|The classes and the rules. This is the part to reuse|

## 星数曲线

```mermaid
xychart-beta
    title "Yevhen-Bozhenko/test-failure-taxonomy 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-27 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `21e22a15aebe` · [字段定义](../../DATASET.md)*
