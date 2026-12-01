# Problem99-io/kodeblue

⭐ 71 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Problem99-io/kodeblue) · [官网](https://problem99.io/kodeblue) · 组织维护

**为 Linux 服务器提供 SOC、事件响应与 SecOps 的常驻安全 agent**

每台 Linux 服务器运行一个 kodeblue agent（非 root 用户），覆盖三类角色：学习主机基线并在秒级察觉敏感文件变化（SOC）；对可疑事件开启独立 agent 会话取证并按策略遏制（事件响应）；每日自查漏洞与检测盲区并调优规则（SecOps）。架构上用零 token 的确定性传感器与过滤器先行降噪，再交给任意 OpenAI 兼容 API 后面的小模型做分诊；未配置模型时传感器与检测仍运行。响应默认 recommend 模式需人工审批，root/管理员密钥等资产从不自动处置。可选 hub 提供机群统一控制台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 token 确定性传感器与过滤器先行，小模型仅处理存留项
- 每事件独立 agent 会话取证，逐步可读的判定输出
- 可逆遏制动作（封 IP/禁密钥/隔离文件）经 root helper 执行
- 可选 hub 为机群提供统一控制台，服务器仅主动外连

## 适用场景

- 为没有 24/7 安全团队的 Linux 服务器提供持续监控
- 自动分诊并处置植入 SSH 密钥、可疑外连等入侵迹象
- 机群场景通过 hub 集中查看事件与审批响应动作

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: **An AI blue team for your Linux servers: SOC, incident response and SecOps in one.** One kodeblue per server, runn
> L18: It is built to run on a small, cheap model behind any OpenAI-compatible API: deterministic sensors and filters do t
> L105: **3. Filter first, model second.** Deterministic sensors and filters cost zero tokens and remove the noise. A smal

## 星数曲线

```mermaid
xychart-beta
    title "Problem99-io/kodeblue 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-12-01"]
    y-axis "stars" 0 --> 77
    line [4, 15, 37, 43, 68, 69, 70, 71, 71]
```

2026-10-27 4 → 2026-12-01 71（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d535b7e6da3b` · [字段定义](../../DATASET.md)*
