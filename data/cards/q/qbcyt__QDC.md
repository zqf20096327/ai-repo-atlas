# qbcyt/QDC

⭐ 10 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/qbcyt/QDC) · 个人维护 · 中文 README

**自托管 AI 电话网关：物理 SIM 来电转 SIP 或语音助手**

将蜂窝调制解调器中的物理 SIM 来电经 Asterisk 路由到 SIP 话机或语音助手，来电者可按 0 请求转人工；同时处理 UTF-8 短信，提供可选路由器辅助以在无 VPS 情况下直连。软件处于 Alpha 预览阶段，组件带自动化测试，但含真实 SIM、话机与云语音服务的完整安装仍需独立验证。离线演示不调用模型、不拨打电话。通话音频启用后才发送至云语音服务，文档提示需审查同意与留存控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 物理 SIM 经 chan_quectel 接入 Asterisk，来电可转 SIP 话机或语音助手
- 按 0 键请求人工接听，未知名来电交由助手处理
- UTF-8 短信收发处理
- 提供 python3 -B demo.py 离线演示（本地策略，不调用模型）

## 适用场景

- 快递/来电分流：未知来电先由语音助手接听，需要时转人工
- 自托管替代云端电话服务，保留 SIM 在本地调制解调器
- 在无 VPS 条件下借助路由器辅助直接接入蜂窝网络

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L8: Keep a physical SIM in a cellular modem and route incoming calls through Asterisk to a SIP handset or a voice assist
> L10: **Alpha preview.** The components have automated tests. A complete installation with a real SIM, handset and cloud 

## 星数曲线

```mermaid
xychart-beta
    title "qbcyt/QDC 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `45574b696b04` · [字段定义](../../DATASET.md)*
