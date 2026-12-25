# makio-san/harfiyen

⭐ 8 · Python · 推送 2026-12-17 · [GitHub](https://github.com/makio-san/harfiyen) · 个人维护

**让小语言模型学会遵循土耳其语指令的训练与评测项目**

面向小语言模型的土耳其语指令遵循训练与评测项目：用可验证奖励（GRPO）训练模型，通过代码检查回答是否满足规则并给出奖励；包含土耳其语敏感文本工具（I/ı 与 İ/i 大小写、带撇号词尾、缩写）、IFEval-TR 24 类规则的评分器（strict/loose、请求级与规则级）、Bootstrap 置信区间统计、CETVEL 选择题知识流失测量，以及防止最终测试集被反复查看的锁定与访问日志机制。截至 2026-12-10 仅完成基座模型测量，尚未训练任何模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- IFEval-TR 24 类规则的评分代码与 strict/loose 双口径报告
- 土耳其语专用文本工具，含 naive 英文逻辑消融模式
- 成功阈值锁定机制：每次查看最终测试均记录日志
- CETVEL 三个选择题任务（1,792 题）的知识流失测量

## 适用场景

- 为土耳其语小模型做指令遵循的强化学习训练
- 对土耳其语模型的指令遵循能力做可复现评测
- 训练过程中防止测试集泄漏并审计结果

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3: Türkçe talimat takibi için doğrulanabilir ödülle eğitim. Küçük bir dil modeline, cevabın kurala uyup uymadığını kodl
> L5: *Alt başlık: küçük dil modellerinde Türkçe talimat takibi için doğrulanabilir ödüllü pekiştirmeli öğrenme.*

## 星数曲线

```mermaid
xychart-beta
    title "makio-san/harfiyen 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-23", "2026-12-25"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-12 6 → 2026-12-25 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `f6c23936bbd8` · [字段定义](../../DATASET.md)*
