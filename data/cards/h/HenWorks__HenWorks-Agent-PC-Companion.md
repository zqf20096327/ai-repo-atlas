# HenWorks/HenWorks-Agent-PC-Companion

⭐ 161 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/HenWorks/HenWorks-Agent-PC-Companion) · 个人维护 · 中文 README

**手机 Hermes Agent 的 PC 端伴侣：本地网络执行任务与对话同步**

HenWorks Agent 安卓应用的 PC 侧伴侣程序（非官方，与 Nous Research 无关联）：在手机与电脑间建立配对后，支持从手机向电脑派发任务由本机 Hermes 执行并回传结果（mesh），以及在电脑与手机之间双向同步 Hermes 对话（handoff），同步按 ID 去重保证幂等。通信为 NaCl 端到端加密，二维码现场配对交换公钥，无云端中转。提供 Release 预编译二进制，也可作为 Hermes 插件一行安装或源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mesh：手机派发任务，电脑 Hermes 执行并回传结果
- handoff：对话双向同步，按 ID upsert + 消息去重保证幂等
- NaCl 端到端加密（Curve25519 + XSalsa20-Poly1305），私钥不出设备
- 仅绑定局域网/Tailscale IP，不绑定 0.0.0.0

## 适用场景

- 出门时把电脑上的对话交接给手机继续使用
- 在手机上远程让家里电脑执行 Agent 任务
- 局域网内安全同步手机与电脑的对话记录

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: - **Run on Computer (mesh)** — dispatch a task from your phone; your computer's Hermes
> L37: hermes plugins install HenWorks/HenWorks-Agent-PC-Companion

## 星数曲线

```mermaid
xychart-beta
    title "HenWorks/HenWorks-Agent-PC-Companion 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 158 --> 163
    line [159, 160, 161, 162, 161, 161]
```

2026-12-19 159 → 2027-01-02 161（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `56d020c5a7b5` · [字段定义](../../DATASET.md)*
