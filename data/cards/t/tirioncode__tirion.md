# tirioncode/tirion

⭐ 123 · PowerShell · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/tirioncode/tirion) · [官网](https://tirioncode.com) · 组织维护

**面向开发者的免费编码 agent，桌面与终端双形态**

Sonar（SonarSource）出品的 beta 版编码 agent，含 Tirion Desktop 与 Tirion CLI 两种形态，使用用户自选的模型服务商或本地模型。会话示例显示其通过代码索引检索并以 file:line 形式回答代码问题，内置工具描述与代码导航可降低 token 消耗，并给出花费/节省估算报告。本仓库仅承载发布版安装包，源码在私有仓库开发，不接受 PR；安装脚本会校验 SHA-256 与 SonarSource 签名，软件为 SonarSource 的专有软件，免费提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Desktop 与 CLI 两种形态，支持自选模型服务商或本地模型
- 基于代码索引回答代码问题，给出 file:line 定位
- 会话花费与节省估算报告（/cost saving）
- 安装包带 SHA-256 清单与 SonarSource 签名校验

## 适用场景

- 在终端或桌面用自有模型对代码库提问与修改
- 控制编码会话的 token 花费并获得节省报告
- 对模型供应商无锁定要求的编码助手选型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Tirion is a free coding agent for your desktop and terminal.**
> L7: By Sonar, now in beta: Tirion Desktop and Tirion CLI use your own model provider, whose usual charges apply, or a lo
> L11: Tirion Desktop, in a session named Shipping fee. A prompt is typed: Which function decides the shipping fee, and wh

## 星数曲线

```mermaid
xychart-beta
    title "tirioncode/tirion 星数(近 19 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 133
    line [14, 16, 22, 28, 33, 49, 53, 60, 62, 66, 81, 94, 114, 118, 119, 121, 122, 123, 123]
```

2026-12-12 14 → 2027-01-02 123（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `065e310dd626` · [字段定义](../../DATASET.md)*
