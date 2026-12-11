# PratikWani8/PhantomShell

⭐ 5 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/PratikWani8/PhantomShell) · 个人维护

**本地优先的安全事件终端：规则引擎检测，本地模型解说**

面向"Ghost in the Machine"AI 挑战开发的本地安全终端与事件调查工作站。通过 psutil/watchdog 监控进程、文件系统与受限终端活动，由 6 条确定性规则计算风险评分，本地 Ollama 运行的 phi4-mini 模型仅用于解读与叙述遥测证据（THE GHOST 人格），不能改变评分或执行命令。Ollama 离线时通过确定性回退引擎保持全部功能。安装仅提供 Windows PowerShell 脚本路径，需 Python 3.11+、Node.js 18+ 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 6 条可解释的确定性检测规则，风险评分 100% 数值化
- 本地 phi4-mini 模型仅作证据解说，禁止改写评分或执行 shell
- Ollama 离线/卸载时自动回退为确定性引擎，功能不减
- 提供 DEMO MODE 模拟场景与 pytest 自动化测试

## 适用场景

- 在本地机器上观察进程与文件系统异常行为
- 以模拟场景演示安全事件检测与解说流程
- 不连云 API 的私有遥测解释与事件调查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: **PhantomShell** is an open-source, local-first interactive security terminal and incident investigation workstatio
> L24: PhantomShell observes explicitly enabled operating-system activity (process appearances, filesystem modifications i
> L30: - **No Hallucinations as Evidence**: Detection rules and risk scores are 100% mathematical and explainable. The LLM

## 星数曲线

```mermaid
xychart-beta
    title "PratikWani8/PhantomShell 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-11-30 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f37b0e05cb8a` · [字段定义](../../DATASET.md)*
