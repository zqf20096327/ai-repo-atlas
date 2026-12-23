# yi-sudo/qwen4-langfix-basalt

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/yi-sudo/qwen4-langfix-basalt) · 个人维护 · 中文 README

**修复 Qwen4-35B-A3B 语言混杂问题的 Basalt 推理引擎补丁**

将主仓库基于 SGLang 的语言混杂修正方案移植到 Basalt v0.7.0 的 qwen4exp 引擎：在输出头 logits 上施加逐词修正，配合 30 种语言探测与置信度门控，不重新拟合数据。通过环境变量 BASALT_LANGFIX 加载 langfix.bin，未设置时输出与原版逐位一致。README 给出开启/关闭修正的泄漏数对比（109/210→21/210）、GSM8K 与 HumanEval 分数、速度测量及匈牙利语等新增语言的测试，并说明仅修补 qwen4exp 模型代码路径、泰语泄漏仍较多的限制。使用需对 Basalt 源码应用 langfix.patch 并编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在输出头 logits 采样前施加修正，兼容 logit_bias、top-k/top-p、grammar 与投机解码 verify 行
- 环境变量开关，未加载时输出与原版 Basalt 逐位一致
- v4 文件含 30 种语言探测与置信度门控，修复匈牙利语变音符号副作用
- 提供内核逐元素校验工具（test_langfix.cu / check_langfix.py）与原始输出 results/

## 适用场景

- Qwen4-35B-A3B 在日文/韩文/繁中等回答中混入简体字或英文词时启用修正
- 在 Basalt 引擎上部署多语言模型并保持准确率不下降
- 为其他模型重新拟合修正文件后用 convert_langfix.py 转换格式

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: The correction from the main page is ported from SGLang to the Qwen4 engine (`qwen4exp`) of Basalt v0.7.0. The metho
> L75: - **Switch:** the environment variable `BASALT_LANGFIX=<file>`. When it is unset, nothing is loaded, no kernel runs
> L148: - **Qwen4 only.** Only the `qwen4exp` model code is patched. Other models' code paths in Basalt are untouched.

## 星数曲线

```mermaid
xychart-beta
    title "yi-sudo/qwen4-langfix-basalt 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-23"]
    y-axis "stars" 4 --> 10
    line [5, 7, 8, 9, 9]
```

2026-12-09 5 → 2026-12-23 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f8c660bd7597` · [字段定义](../../DATASET.md)*
