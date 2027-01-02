# RazvanR1/Vatra

⭐ 43 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/RazvanR1/Vatra) · [官网](https://razvanr1.github.io/Vatra/) · 个人维护 · 中文 README

**给 Home Assistant 用户的本地习惯学习与异常提示大脑**

以 Home Assistant add-on 形式运行的本地家庭大脑：观察 HA 状态变化并记录来源（人/设备/自动化），从人的行为中挖掘时间型与序列型习惯，先在历史数据上回测再生成原生 HA 自动化提案，经手机通知批准后创建且可撤销。另提供逐小时基线的异常检测、失效设备清理、按发票价计算设备成本、周报与假期模式。AI 部分可选：领域 agent 与 Jarvis 对话/语音需本地 Ollama 或 OpenAI 兼容服务器，无 AI 时其余功能仍可用。需 HA OS/Supervised。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 习惯挖掘先回测历史再提案，生成的自动化可读、可编辑、可撤销
- 锁定/警报/阀门等重要设备强制审批，shell 命令与 Supervisor 调用被直接阻断
- 可选本地 AI agent（气候/能源/安全/服务器域）与 Jarvis 语音对话
- 全部数据存于本机 SQLite，无云、无遥测

## 适用场景

- 让家庭自动化系统从我的日常作息里学习并提议自动化
- 及时发现传感器静默、设备反复开关、门窗异常长时间开启
- 清理已失联或无数据的僵尸设备实体
- 通过语音助手在本地向家里的大脑提问和下指令

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L18: Everything runs on your hardware. The AI part (Ollama) is optional and only used when it adds value.
> L74: - Home Assistant **OS** or **Supervised** (it is an add-on / app).
> L78:  (tested with `qwen3.5:9b` on a 12 GB GPU). Without it, everything except the agents and Jarvis still works.

## 星数曲线

```mermaid
xychart-beta
    title "RazvanR1/Vatra 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 44
    line [39, 40, 39, 38, 39, 41, 43, 43]
```

2026-12-03 39 → 2027-01-02 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1f71fe825d3c` · [字段定义](../../DATASET.md)*
