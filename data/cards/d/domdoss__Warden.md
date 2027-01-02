# domdoss/Warden

⭐ 178 · HTML · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/domdoss/Warden) · [官网](https://aionsystems.ca) · 个人维护

**本地优先的桌面个人 AI 助手，可直接操作电脑**

Warden 是一个运行在本机的个人 AI 助手（dockbox.dev 的 fork），采用"座位"架构：一个主 LLM 负责应答并直接执行浏览器、桌面、shell、文件等操作，把邮件日历、重型代码等移交专属座位。本地推理默认由 Strata 引擎承担，Ollama 服务 toolcall 与嵌入模型，云端模型可按角色混入。README 以显著警告声明无沙箱、与用户同权限运行并可视风险自负；后台子代理任务通过确定性 churn 检测器与按需监督（非自动 watchdog）管理，结果经收件箱回传并自动续链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 座位架构：单一主 LLM 直接执行浏览器/桌面/shell，按职责移交专属座位
- 本地优先：Strata 引擎运行主模型，Ollama 服务 toolcall 与嵌入模型，云模型按角色混入
- 默认座位模型为 35B MoE（3B 激活参数），小模型可监督大模型
- 后台任务经确定性 churn 检测器提醒、收件箱回传并自动重试/续链

## 适用场景

- 在个人电脑上运行一个能操作浏览器、终端和文件的本地 AI 助手
- 混合使用本地与云端模型处理不同复杂度的任务
- 让后台子代理自动执行多步骤长任务并汇报结果

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L43: Warden is a personal AI assistant that lives on your desktop. It is **local-first and cloud-friendly**: local model
> L49: A single LLM — **Warden**, the captain's first officer — runs the show, and it is the only thing you talk to. It bo
> L71: This is the counterintuitive part: the seat can be a model with very few *active* parameters, and that's by design.

## 星数曲线

```mermaid
xychart-beta
    title "domdoss/Warden 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 170 --> 179
    line [171, 174, 175, 176, 177, 178, 178]
```

2026-12-04 171 → 2027-01-02 178（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3a00f53c9449` · [字段定义](../../DATASET.md)*
