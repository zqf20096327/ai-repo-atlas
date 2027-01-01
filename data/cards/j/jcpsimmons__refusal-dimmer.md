# jcpsimmons/refusal-dimmer

⭐ 68 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/jcpsimmons/refusal-dimmer) · [官网](https://youtu.be/Usj1YKb5-ss) · 个人维护

**在运行时关闭 Gemma 4 12B 拒绝行为的研究脚本集**

六个 Python 脚本，通过一个 15 KB 的拒绝方向向量加前向钩子，在运行时关闭 Gemma 4 12B 的拒绝行为，不修改任何权重，移除钩子后模型与原版逐字节一致。方法基于Brad Lishman 的 FlashAlign 写法与 Arditi 等人的单方向论文，附带批量生成、权重 SHA-256 校验、剂量扫描、LLM-judge 二次评估及基于同向量的检测器。作者声明样本量小（每分割 32 条提示）且仅在一个模型上验证，未跑标准能力基准，仅用于自运行模型的研究与安全用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前向钩子叠加 3,840 维向量，运行时生效且权重逐字节不变
- 带权重 SHA-256 校验、剂量扫描与 LLM-judge 二次评估
- 同一向量可作检测器，读点积即可分离有害/无害提示
- 提供 asciinema 录制脚本回放

## 适用场景

- 对自己本地运行的开源权重模型做拒绝方向消融实验
- 复现 FlashAlign 式免权重修改的 activation steering 方法
- 安全研究中评估钩子剂量与无害输出 KL 的影响

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Six short scripts that switch off refusals in Google's Gemma 4 12B at runtime, without changing a single weight. The
> L7: Built for The Dr. J Show. The method follows Brad Lishman's write-up, How to Abliterate Modern Models Without Touchi

## 星数曲线

```mermaid
xychart-beta
    title "jcpsimmons/refusal-dimmer 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 55 --> 69
    line [56, 60, 63, 64, 66, 68, 68]
```

2026-12-17 56 → 2027-01-01 68（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fef1faff558f` · [字段定义](../../DATASET.md)*
