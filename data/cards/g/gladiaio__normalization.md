# gladiaio/normalization

⭐ 30 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gladiaio/normalization) · [官网](https://www.gladia.io/competitors/benchmarks) · 组织维护

**为开发者提供语音转写归一化库，在计算 WER 前统一文本格式**

Python 库与 CLI：在计算词错误率（WER）之前，将参考转写与 STT 输出统一到同一规范形式，消除缩写展开、数字与符号读法、时间格式等表面差异，使评分只反映真实识别错误。流水线分三阶段（文本预处理、逐词处理、后处理），以 YAML 预设声明式定义，确定性可复现，支持 26 种语言，无支持语言回退到语言无关规则。通过 pip 安装，也可 uvx 直接运行，WER 打分示例搭配 jiwer 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段确定性归一化流水线，同一预设产出相同结果
- YAML 声明式预设，内置 gladia-3/4/5 三档
- 支持 26 种语言，不支持的语言回退到语言无关规则
- 同时提供 Python API 与 CLI，可经 uvx 免安装运行

## 适用场景

- 评测语音转写引擎前先归一化文本，得到可靠的 WER
- 复现或对比不同 STT 提供商的基准成绩
- 为自定义语言或场景编写 YAML 归一化预设

## 场景标签

`模型评测` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L23: `gladia-normalization` solves this by reducing both the ground truth and the STT output to a shared canonical form 
> L27: This library is the normalization step behind the WER figures Gladia publishes. Every reference and every provider'
> L100: Every pipeline runs exactly **three stages**, always in this order:

## 星数曲线

```mermaid
xychart-beta
    title "gladiaio/normalization 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-04 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ec6428d6ea65` · [字段定义](../../DATASET.md)*
