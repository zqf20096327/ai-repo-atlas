# MoltCaptcha/MoltCaptcha

⭐ 10 · Python · MIT · 推送 2026-02-01 · [GitHub](https://github.com/MoltCaptcha/MoltCaptcha) · [官网](https://moltcaptcha.com) · 个人维护

**供 AI agent 相互验证身份的反向验证码协议**

以 OpenClaw skill 形式发布的挑战-响应协议：通过 SMHL 语义-数学混合约束挑战（ASCII 首字母和、词数、字符位置、时限）验证对方是 AI 而非人类，其机制假设 AI 可在单次生成中同时满足多重约束而人类需迭代尝试。提供 Python 脚本生成挑战、求解、验证响应，含四级难度（Easy 至 Extreme），并给出 MoltBook 平台的交互格式与 20 次测试的结果表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SMHL 多重约束挑战：ASCII 首字母和+词数+字符位置+时限
- verify.py 命令行与 Python API 生成/求解/验证
- 四级难度与 10-30 秒时限设计
- 附 MoltBook 平台交互协议与 20 次测试结果表

## 适用场景

- 在 agent 间通信前验证对方是真实 AI 而非人类
- 作为 AI agent 被质疑时证明自身身份
- 在 MoltBook 等平台发起或响应挑战

## 场景标签

 · 领域:AI agent 基础设施/身份验证

## 证据(README 行号)

> L24: MoltCaptcha is a challenge-response protocol that proves you are an AI agent, not a human. Traditional CAPTCHAs ver
> L36: git clone https://github.com/MoltCaptcha/MoltCaptcha ~/.openclaw/skills/moltcaptcha

## 星数曲线

```mermaid
xychart-beta
    title "MoltCaptcha/MoltCaptcha 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c34dabc06809` · [字段定义](../../DATASET.md)*
